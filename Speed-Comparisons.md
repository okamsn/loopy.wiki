
# Table of Contents

1.  [Table of Contents](#org331b6f8):
2.  [Benchmark Process](#orgf962383)
3.  [Benchmark Results](#org3dafc68)
    1.  [For Clauses](#orgc19f6ee)
    2.  [Iteration Clauses](#org41326be)
    3.  [Accumulation Clauses](#org9ee8751)
    4.  [Destructuring](#org4fb1a4d)

<div class="org-center">
<p>
<b>NOTE</b>: As Loopy develops, these examples and results might become out of
date. For the most up-to-date information, refer to <a href="https://github.com/okamsn/loopy/blob/master/doc/loopy-doc.org">this package&rsquo;s
documentation</a>, which is installed with the package as the Info file <code>loopy</code>.
</p>

<p>
Additionally, this information can/should probably be expanded to compare to
several other approaches.
</p>
</div>

---

This file contains benchmarks comparing `cl-loop`, `loopy`, some of the built-in
C functions like `mapcar` and `mapcan`, some of CL Lib’s functions like
`cl-mapcar` and `cl-mapcan`, some of [Dash’s functions](https://github.com/magnars/dash.el) like `-map` and
`-mapcat`, and some Seq functions like `seq-reduce`.

In general, for simple cases, they can be sorted from fastest to slowest as

1.  C functions like `mapcar` and `apply`
2.  `loopy` and `cl-loop` (as far as these benchmarks cover)
3.  `-map` (but not `-count`)
4.  Seq&rsquo;s functions

The C functions are fastest because they are in C, and Dash’s functions are
should be faster because they try to be [pure and side-effect free](https://www.gnu.org/software/emacs/manual/html_node/elisp/Standard-Properties.html) (which allows
for better optimizations). The Dash results were better when testing on Emacs
27, but both `loopy` and `cl-loop` closed the gap (and in several cases passed)
when testing with Emacs 28 with native compilation.

For straightforward cases, `loopy` and `cl-loop` are overkill.  They allow a lot
more flexibility with branch code in loops, but they can&rsquo;t be the C functions in
terms of speed.

One important (for these tests) difference between `loopy` and `cl-loop`, is
that, in `loopy`, all iteration variables are bound to `nil` until their
respective iteration command is run.  This consistency is deemed useful for
predictability, but can require extra variables and assignments, making it
slower and not directly comparable to what `cl-loop` is doing.  Regardless,
`loopy` is usually about the same speed if not faster.


<a id="org331b6f8"></a>

# Table of Contents     :TOC:

-   [BROKEN LINK: benchmark-process]
-   [BROKEN LINK: benchmark-results]
    -   [BROKEN LINK: for-clauses]
    -   [BROKEN LINK: iteration-clauses]
    -   [BROKEN LINK: accumulation-clauses]
    -   [BROKEN LINK: destructuring]


<a id="orgf962383"></a>

# Benchmark Process

`loopy` tries to follow the same logic as `cl-loop`, but in being more
flexible in some cases, it cannot always implement concepts as efficiently as
`cl-loop`.  However, for general cases, they should be more or less the same.

These comparisons are made using macros listed in user Alphapapa’s useful
[Emacs Package Dev Handbook](https://github.com/alphapapa/emacs-package-dev-handbook#benchmarking).  For completeness, they are copied below.

    (require 'cl-lib)
    
    ;;;###autoload
    (cl-defmacro bench (&optional (times 100000) &rest body)
      "Call `benchmark-run-compiled' on BODY with TIMES iterations, returning list suitable for Org source block evaluation.
    Garbage is collected before calling `benchmark-run-compiled' to
    avoid counting existing garbage which needs collection."
      (declare (indent defun))
      `(progn
         (garbage-collect)
         (list '("Total runtime" "# of GCs" "Total GC runtime")
               'hline
               (benchmark-run-compiled ,times
                 (progn
                   ,@body)))))
    
    ;;;###autoload
    (cl-defmacro bench-multi (&key (times 1) forms ensure-equal raw)
      "Return Org table as a list with benchmark results for FORMS.
    Runs FORMS with `benchmark-run-compiled' for TIMES iterations.
    
    When ENSURE-EQUAL is non-nil, the results of FORMS are compared,
    and an error is raised if they aren't `equal'. If the results are
    sequences, the difference between them is shown with
    `seq-difference'.
    
    When RAW is non-nil, the raw results from
    `benchmark-run-compiled' are returned instead of an Org table
    list.
    
    If the first element of a form is a string, it's used as the
    form's description in the bench-multi-results; otherwise, forms
    are numbered from 0.
    
    Before each form is run, `garbage-collect' is called."
      ;; MAYBE: Since `bench-multi-lexical' byte-compiles the file, I'm not sure if
      ;; `benchmark-run-compiled' is necessary over `benchmark-run', or if it matters.
      (declare (indent defun))
      (let*((keys (gensym "keys"))
            (result-times (gensym "result-times"))
            (header '(("Form" "x faster than next" "Total runtime" "# of GCs" "Total GC runtime")
                      hline))
            ;; Copy forms so that a subsequent call of the macro will get the original forms.
            (forms (cl-copy-list forms))
            (descriptions (cl-loop for form in forms
                                   for i from 0
                                   collect (if (stringp (car form))
                                               (prog1 (car form)
                                                 (setf (nth i forms) (cadr (nth i forms))))
                                             i))))
        `(unwind-protect
             (progn
               (defvar bench-multi-results nil)
               (let* ((bench-multi-results (make-hash-table))
                      (,result-times (sort (list ,@(cl-loop for form in forms
                                                            for i from 0
                                                            for description = (nth i descriptions)
                                                            collect `(progn
                                                                       (garbage-collect)
                                                                       (cons ,description
                                                                             (benchmark-run-compiled ,times
                                                                               ,(if ensure-equal
                                                                                    `(puthash ,description ,form bench-multi-results)
                                                                                  form))))))
                                           (lambda (a b)
                                             (< (cl-second a) (cl-second b))))))
                 ,(when ensure-equal
                    `(cl-loop with ,keys = (hash-table-keys bench-multi-results)
                              for i from 0 to (- (length ,keys) 2)
                              unless (equal (gethash (nth i ,keys) bench-multi-results)
                                            (gethash (nth (1+ i) ,keys) bench-multi-results))
                              do (if (sequencep (gethash (car (hash-table-keys bench-multi-results)) bench-multi-results))
                                     (let* ((k1) (k2)
                                            ;; If the difference in one order is nil, try in other order.
                                            (difference (or (setq k1 (nth i ,keys)
                                                                  k2 (nth (1+ i) ,keys)
                                                                  difference (seq-difference (gethash k1 bench-multi-results)
                                                                                             (gethash k2 bench-multi-results)))
                                                            (setq k1 (nth (1+ i) ,keys)
                                                                  k2 (nth i ,keys)
                                                                  difference (seq-difference (gethash k1 bench-multi-results)
                                                                                             (gethash k2 bench-multi-results))))))
                                       (user-error "Forms' bench-multi-results not equal: difference (%s - %s): %S"
                                                   k1 k2 difference))
                                   ;; Not a sequence
                                   (user-error "Forms' bench-multi-results not equal: %s:%S %s:%S"
                                               (nth i ,keys) (nth (1+ i) ,keys)
                                               (gethash (nth i ,keys) bench-multi-results)
                                               (gethash (nth (1+ i) ,keys) bench-multi-results)))))
                 ;; Add factors to times and return table
                 (if ,raw
                     ,result-times
                   (append ',header
                           (bench-multi-process-results ,result-times)))))
           (unintern 'bench-multi-results nil))))
    
    (defun bench-multi-process-results (results)
      "Return sorted RESULTS with factors added."
      ;; (setq results (sort results (-on #'< #'cl-second)))
      (setq results (cl-sort results #'< :key #'cl-second))
      (cl-loop with length = (length results)
               for i from 0 to (1- length)
               for description = (car (nth i results))
               for factor = (if (< i (1- length))
                                (format "%.2f" (/ (cl-second (nth (1+ i) results))
                                                  (cl-second (nth i results))))
                              "slowest")
               collect (append (list description factor)
                               (list (format "%.6f" (cl-second (nth i results)))
                                     (cl-third (nth i results))
                                     (if (> (cl-fourth (nth i results)) 0)
                                         (format "%.6f" (cl-fourth (nth i results)))
                                       0)))))


<a id="org3dafc68"></a>

# Benchmark Results


<a id="orgc19f6ee"></a>

## For Clauses

The following clauses don’t have exact equivalents in Loopy, but most can be
mimicked by using Emacs’s built-in functions and the `list` loop command.  See
the section [BROKEN LINK: for-clauses] under *Translating &hellip;* for the relevant function.

-   `for VAR being the symbols`
-   `for VAR being the hash-keys`
-   `for VAR being the hash-values`
-   `for VAR being the key-codes`
-   `for VAR being the key-bindings`
-   `for VAR being the key-bindings`
-   `for VAR being the key-seqs`
-   `for VAR being the overlays`
-   `for VAR being the intervals`
-   `for VAR being the frames`
-   `for VAR being the windows`
-   `for VAR being the buffers`

-   `for VAR from EXPR1 to EXPR2 by EXPR3`: When using the keywords (&ldquo;CL style&rdquo;),
    these expand to basically the same code.  When using the positional arguments
    with variables (instead of printed numbers), `loopy` has to check the
    direction at run time, which results in slower code via `funcall`.
    
    It seems faster to be able to use the numbers directly in the code instead of
    creating variables.  In the table below, it is almost 69% slower to use
    variables.
    
    Interestingly, even when running the same number of steps, it seems that
    stepping by 1 is faster than by other increments.
    
        ;; one thousand steps tested ten thousand times
        (bench-multi
          :times 10000
          :forms (("cl-loop" (cl-loop for i from 1 to 1000))
                  ("loopy cl-style" (loopy (numbers i :from 1 :to 1000)))
                  ("loopy python-style" (loopy (numbers i 1 1000)))
        
                  ("cl-loop by 1" (cl-loop for i from 1 to 1000 by 1))
                  ("loopy cl-style by 1" (loopy (numbers i :from 1 :to 1000 :by 1)))
                  ("loopy python-style by 1" (loopy (numbers i 1 1000 1)))
        
                  ;; Tests other increment but same number of steps.
                  ("cl-loop by 3" (cl-loop for i from 3 to 3000 by 3))
                  ("loopy cl-style by 3" (loopy (numbers i :from 3 :to 3000 :by 3)))
                  ("loopy python-style by 3" (loopy (numbers i 3 3000 3)))
        
                  ;; With variables.
                  ("cl-loop with vars" (cl-loop with start = 1 and end = 1000 and step = 1
                                                for i from start to end by step))
                  ("loopy cl-style with vars" (loopy (with (start 1) (end 1000) (step 1))
                                                     (numbers i :from start :to end :by step)))
                  ("loopy python-style with vars" (loopy (with (start 1) (end 1000) (step 1))
                                                         (numbers i start end step)))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">loopy python-style</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.262468</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop by 1</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.262500</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy cl-style</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.262936</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy cl-style by 1</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.263450</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy python-style by 1</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.263473</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-right">1.49</td>
    <td class="org-right">0.263483</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy python-style by 3</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.392483</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy cl-style by 3</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.392819</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop by 3</td>
    <td class="org-right">1.10</td>
    <td class="org-right">0.393508</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop with vars</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.431381</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy cl-style with vars</td>
    <td class="org-right">1.59</td>
    <td class="org-right">0.432137</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy python-style with vars</td>
    <td class="org-right">slowest</td>
    <td class="org-right">0.688223</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `for VAR in LIST by FUNCTION`:
    
        (let ((l (number-sequence 1 100)))
          (bench-multi
            :times 10000
            :forms (("cl-loop" (cl-loop for i in l))
                    ("loopy" (loopy (list i l)))
                    ;; These shouldn’t be different.
                    ("cl-loop with function" (cl-loop for i in l by #'cdr))
                    ("loopy with function" (loopy (list i l :by #'cdr))))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">loopy with function</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.025758</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-right">1.01</td>
    <td class="org-right">0.025881</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-right">1.02</td>
    <td class="org-right">0.026019</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop with function</td>
    <td class="org-right">slowest</td>
    <td class="org-right">0.026655</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `for VAR on LIST by FUNCTION`: This has slightly different behavior.
    
    In `cl-loop`, the below `i` is bound to the value of `l` immediately, before
    the loop body is run.
    
        (let ((l (number-sequence 1 100)))
          (bench-multi
            :times 10000
            :forms (("cl-loop" (cl-loop for i on l))
                    ("loopy" (loopy (cons i l)))
                    ;; These shouldn’t be different.
                    ("cl-loop with function" (cl-loop for i on l by #'cdr))
                    ("loopy with function" (loopy (cons i l :by #'cdr))))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-right">1.01</td>
    <td class="org-right">0.017197</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop with function</td>
    <td class="org-right">1.40</td>
    <td class="org-right">0.017314</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-right">1.01</td>
    <td class="org-right">0.024299</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy with function</td>
    <td class="org-right">slowest</td>
    <td class="org-right">0.024485</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `for VAR in-ref LIST by FUNCTION`:
    
        (let ((l (number-sequence 1 100)))
          (bench-multi
            :times 10000
            :forms (("cl-loop" (cl-loop for i in-ref l))
                    ("loopy" (loopy (list-ref i l)))
                    ;; These shouldn’t be different.
                    ("cl-loop with function" (cl-loop for i in-ref l by #'cdr))
                    ("loopy with function" (loopy (list-ref i l :by #'cdr))))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.017130</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop with function</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.017137</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy with function</td>
    <td class="org-right">1.01</td>
    <td class="org-right">0.017157</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-right">slowest</td>
    <td class="org-right">0.017380</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `for VAR across ARRAY`:
    
        (let ((a (make-vector 1000 1)))
          (bench-multi
            :times 10000
            :forms (("cl-loop" (cl-loop for i across a))
                    ("loopy" (loopy (array i a))))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-left">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-left">1.14</td>
    <td class="org-right">0.433241</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-left">slowest</td>
    <td class="org-right">0.495099</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `for VAR across-ref ARRAY`:
    
        (let ((a (make-vector 1000 1)))
          (bench-multi
            :times 10000
            :forms (("cl-loop" (cl-loop for i across-ref a))
                    ("loopy" (loopy (array-ref i a))))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-left">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-left">1.28</td>
    <td class="org-right">0.276715</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-left">slowest</td>
    <td class="org-right">0.354138</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `for VAR being the elements of SEQUENCE`:
    
        (let ((a (make-vector 1000 1))
              (l (make-list 1000 1)))
          (bench-multi
            :times 10000
            :forms (("cl-loop array" (cl-loop for i being the elements of a))
                    ("loopy array" (loopy (seq i a)))
                    ("cl-loop list" (cl-loop for i being the elements of l))
                    ("loopy list" (loopy (seq i l))))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">loopy list</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.639563</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop list</td>
    <td class="org-right">1.25</td>
    <td class="org-right">0.640058</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy array</td>
    <td class="org-right">1.04</td>
    <td class="org-right">0.797108</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop array</td>
    <td class="org-right">slowest</td>
    <td class="org-right">0.825234</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `for VAR being the elements of-ref SEQUENCE`:
    
        (let ((a (make-vector 1000 1))
              (l (make-list 1000 1)))
          (bench-multi
            :times 10000
            :forms (("cl-loop array" (cl-loop for i being the elements of-ref a))
                    ("loopy array" (loopy (seq-ref i a)))
                    ("cl-loop list" (cl-loop for i being the elements of-ref l))
                    ("loopy list" (loopy (seq-ref i l))))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">cl-loop array</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.278885</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy array</td>
    <td class="org-right">1.04</td>
    <td class="org-right">0.279238</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy list</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.289703</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop list</td>
    <td class="org-right">slowest</td>
    <td class="org-right">0.290474</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `for VAR = EXPR1 then EXPR2`: Differences are due to the implementation of
    `repeat` vs `cycle`.
    
        (bench-multi
          :times 10000
          :forms (("cl-loop" (cl-loop for i = 0 then (1+ i)
                                      repeat 100))
                  ("loopy" (loopy (set i 0 (1+ i))
                                  (cycle 100)))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-left">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-left">1.01</td>
    <td class="org-right">0.048465</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-left">slowest</td>
    <td class="org-right">0.048762</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>


<a id="org41326be"></a>

## Iteration Clauses

The clauses `always`, `never`, `thereis`, and `iter-by` are currently not
implemented in Loopy, but their usages can be matched with existing
(though currently less convenient) loop commands.

-   `repeat`:
    
        (bench-multi
          :times 1000
          :forms (("cl-loop" (cl-loop repeat 100))   ; Uses `>=' and `1-'.
                  ("loopy" (loopy (cycle 100))))) ; Uses `<' and `1+'.
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-left">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-left">1.04</td>
    <td class="org-right">0.002680</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-left">slowest</td>
    <td class="org-right">0.002779</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `while`: In `loopy`, the `while` command is short for `(when COND (leave))`
    and is evaluated in place.  In `cl-loop`, the `while` clause adds a
    condition to the internal `while` loop.  This is probably the cause of any
    difference in speed, though in practice it would only be a very small part
    of the loop&rsquo;s execution time.
    
        (bench-multi
          :times 10000
          :forms (("cl-loop v1" (cl-loop while t repeat 100))
                  ("loopy v1" (loopy (while t) (repeat 100)))
                  ;; Try opposite order.
                  ("cl-loop v2" (cl-loop repeat 100 while t))
                  ("loopy v2" (loopy (repeat 100) (while t)))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">loopy v1</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.027067</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy v2</td>
    <td class="org-right">1.02</td>
    <td class="org-right">0.027115</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop v1</td>
    <td class="org-right">1.03</td>
    <td class="org-right">0.027617</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop v2</td>
    <td class="org-right">slowest</td>
    <td class="org-right">0.028419</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `until`: See the details of `while` above for a possible explanation of any
    differences.
    
        (bench-multi
          :times 10000
          :forms (("cl-loop v1" (cl-loop until nil repeat 100))
                  ("loopy v1" (loopy (until nil) (repeat 100)))
                  ;; Try opposite order.
                  ("cl-loop v2" (cl-loop repeat 100 until nil))
                  ("loopy v2" (loopy (repeat 100) (until nil)))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">loopy v1</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.026887</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy v2</td>
    <td class="org-right">1.02</td>
    <td class="org-right">0.027005</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop v2</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.027451</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop v1</td>
    <td class="org-right">slowest</td>
    <td class="org-right">0.027484</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>


<a id="org9ee8751"></a>

## Accumulation Clauses

`cl-loop` uses special considerations for `append`, `collect`, and `nconc`
using combinations `append`, `nconc`, `push`, `nreverse`, and `reverrse`
depending on how variables are being declared and used.  `loopy` is currently
much simpler, such as using `push` and `nreverse` for `collect` when no
explicitly variable is given (as in `(collect some-val)`) and using `append`
otherwise.

You should note that naming the variables into which you `append`,
`collect`, or `nconc` can be much slower, since the macros can no longer use
tricks with `reverse` and `nreverse`.  If they did, you might try to access
the accumulation variable before it was reversed.  More control can be used
via the `accum-opt` special macro argument.

-   `collect`:
    
        (let ((l (number-sequence 1 1000)))
          (bench-multi
            :times 10000
            :forms (("cl-loop" (cl-loop for i in l
                                        collect (* (1+ i) 2)))
                    ("loopy" (loopy (list i l)
                                    (collect (* (1+ i) 2))))
                    ("mapcar" (mapcar (lambda (i) (* (1+ i) 2)) l))
                    ("cl-mapcar" (cl-mapcar (lambda (i) (* (1+ i) 2)) l))
                    ("dash" (-map (lambda (i) (* (1+ i) 2)) l))
                    ("anaphoric dash" (--map (* (1+ it) 2) l))
                    ("dolist" (let ((result))
                                (dolist (i l (nreverse result))
                                  (push (* (1+ i) 2) result)))))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">dolist</td>
    <td class="org-right">1.02</td>
    <td class="org-right">0.651358</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-right">1.01</td>
    <td class="org-right">0.663928</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-right">1.44</td>
    <td class="org-right">0.667420</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">dash</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.963277</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-mapcar</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.963896</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapcar</td>
    <td class="org-right">1.04</td>
    <td class="org-right">0.964183</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">anaphoric dash</td>
    <td class="org-right">slowest</td>
    <td class="org-right">1.005722</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `append` and `nconc`:
    
        (let ((l (number-sequence 1 1000)))
          (bench-multi
            :times 10000
            :forms (("cl-loop append" (cl-loop for i in l
                                               append (list (* (1+ i) 2)
                                                            (* (1+ i) 3))))
                    ("cl-loop nconc" (cl-loop for i in l
                                              nconc (list (* (1+ i) 2)
                                                          (* (1+ i) 3))))
                    ("loopy append" (loopy (list i l)
                                           (append (list (* (1+ i) 2)
                                                         (* (1+ i) 3)))))
                    ("loopy nconc" (loopy (list i l)
                                          (nconc (list (* (1+ i) 2)
                                                       (* (1+ i) 3)))))
                    ("mapcan" (mapcan (lambda (i) (list (* (1+ i) 2)
                                                        (* (1+ i) 3)))
                                      l)) ; C function.
                    ("cl-mapcan" (cl-mapcan (lambda (i) (list (* (1+ i) 2)
                                                              (* (1+ i) 3)))
                                            l))
                    ("dash" (-mapcat (lambda (i) (list (* (1+ i) 2)
                                                       (* (1+ i) 3)))
                                     l))
                    ("anaphoric dash" (--mapcat (list (list (* (1+ it) 2)
                                                            (* (1+ it) 3)))
                                                l)))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">cl-loop nconc</td>
    <td class="org-right">1.01</td>
    <td class="org-right">1.431169</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy nconc</td>
    <td class="org-right">1.05</td>
    <td class="org-right">1.444169</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapcan</td>
    <td class="org-right">1.00</td>
    <td class="org-right">1.518999</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-mapcan</td>
    <td class="org-right">1.16</td>
    <td class="org-right">1.521155</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop append</td>
    <td class="org-right">1.10</td>
    <td class="org-right">1.768662</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">anaphoric dash</td>
    <td class="org-right">1.03</td>
    <td class="org-right">1.941612</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy append</td>
    <td class="org-right">1.16</td>
    <td class="org-right">1.999173</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">dash</td>
    <td class="org-right">slowest</td>
    <td class="org-right">2.320142</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `concat`: This difference might be because `cl-loop` uses `cl-callf`, while
    `loopy` currently uses `concat` and `setq` in all cases.
    
    `seq-mapcat` and `mapconcat` might be much faster because they only call
    `concat` once after mapping across all values. On the other hand, `loopy`
    and `cl-loop` currently call `concat` for each iteration. On the other
    hand, `cl-loop` calls `concat` for each iteration, as does `loopy` if the
    accumulation variable is explicitly named.
    
        (let ((l (make-list 100 (make-string 100 ?a))))
          (bench-multi
            :times 1000
            :forms (("cl-loop" (cl-loop for i in l concat (capitalize i)))
                    ;; Here, `loopy' calls `concat' once:
                    ("loopy implicit" (loopy (list i l) (concat (capitalize i))))
                    ;; Here, `loopy', calls `concat' each iteration:
                    ("loopy explicit" (loopy (list i l) (concat my-str (capitalize i))))
                    ("mapconcat" (mapconcat #'capitalize l "")) ; C function.
                    ("concat" (apply #'concat (mapcar #'capitalize l)))
                    ;; `cl-concatenate' is alias of `seq-concatenate'.
                    ("cl-concatenate" (apply #'cl-concatenate 'string
                                             (mapcar #'capitalize l)))
                    ("seq-macpcat" (seq-mapcat #'capitalize l 'string)))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">concat</td>
    <td class="org-right">1.01</td>
    <td class="org-right">0.228874</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-concatenate</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.231995</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">seq-macpcat</td>
    <td class="org-right">1.03</td>
    <td class="org-right">0.232622</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapconcat</td>
    <td class="org-right">1.02</td>
    <td class="org-right">0.238497</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy implicit</td>
    <td class="org-right">3.17</td>
    <td class="org-right">0.244310</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy explicit</td>
    <td class="org-right">1.01</td>
    <td class="org-right">0.774461</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-right">slowest</td>
    <td class="org-right">0.783207</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `vconcat`: As with `concat` above, `cl-loop` calls `concat` for each
    iteration, while other functions create a list of sequences and then call
    `concat` once.
    
        (let* ((l (make-list 100 (number-sequence 1 1000))))
          (bench-multi
            :times 1000
            :forms (("cl-loop" (cl-loop for i in l
                                        vconcat (cdr i)))
                    ("loopy implicit" (loopy (list i l) (vconcat (cdr i))))
                    ("loopy explicit" (loopy (list i l) (vconcat my-vect (cdr i))))
                    ("vconcat" (apply #'vconcat (mapcar #'cdr l)))
                    ("cl-concatenate" (apply #'cl-concatenate 'vector
                                             (mapcar #'cdr l)))
                    ;; This concatenates once after the `cdr' of each list is gotten.
                    ("seq-macpcat" (seq-mapcat #'cdr l 'vector)))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">seq-macpcat</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.559997</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-concatenate</td>
    <td class="org-right">1.00</td>
    <td class="org-right">0.560870</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy implicit</td>
    <td class="org-right">1.01</td>
    <td class="org-right">0.561155</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">vconcat</td>
    <td class="org-right">52.76</td>
    <td class="org-right">0.564348</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-right">1.00</td>
    <td class="org-right">29.774690</td>
    <td class="org-right">37</td>
    <td class="org-right">5.212632</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy explicit</td>
    <td class="org-right">slowest</td>
    <td class="org-right">29.788736</td>
    <td class="org-right">37</td>
    <td class="org-right">5.213497</td>
    </tr>
    </tbody>
    </table>

-   `count`: Not sure why `-count` is so much faster than the others.
    
        (let* ((l (loopy (cycle 1000) (collect (cl-evenp (random 2))))))
          (bench-multi
            :times 10000
            :forms (("cl-loop" (cl-loop for i in l count i))
                    ("loopy" (loopy (list i l) (count i)))
                    ("cl-count" (cl-count t l))
                    ("cl-count-if" (cl-count-if #'identity l))
                    ("seq-count" (seq-count #'identity l))
                    ("-count" (-count #'identity l)))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">-count</td>
    <td class="org-right">1.55</td>
    <td class="org-right">0.241444</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-count</td>
    <td class="org-right">1.01</td>
    <td class="org-right">0.373984</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-right">1.02</td>
    <td class="org-right">0.378541</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-right">1.94</td>
    <td class="org-right">0.385982</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-count-if</td>
    <td class="org-right">1.07</td>
    <td class="org-right">0.750654</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">seq-count</td>
    <td class="org-right">slowest</td>
    <td class="org-right">0.799656</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `sum`:
    
        (let* ((l (number-sequence 1 1000)))
          (bench-multi
            :times 10000
            :forms (("cl-loop" (cl-loop for i in l sum (1+ i)))
                    ("loopy" (loopy (list i l) (sum (1+ i))))
                    ("mapcar and apply" (apply #'+ (mapcar #'1+ l)))
                    ("mapcar and cl-reduce" (cl-reduce #'+ (mapcar #'1+ l)))
                    ("mapcar and seq-reduce" (seq-reduce #'+ (mapcar #'1+ l) 0))
                    ("mapcar and -reduce" (-reduce #'+ (mapcar #'1+ l))))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">mapcar and apply</td>
    <td class="org-right">1.13</td>
    <td class="org-right">0.426344</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-right">1.01</td>
    <td class="org-right">0.483621</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-right">1.33</td>
    <td class="org-right">0.487986</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapcar and -reduce</td>
    <td class="org-right">1.79</td>
    <td class="org-right">0.647770</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapcar and cl-reduce</td>
    <td class="org-right">1.04</td>
    <td class="org-right">1.157679</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapcar and seq-reduce</td>
    <td class="org-right">slowest</td>
    <td class="org-right">1.198302</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `maximize`:
    
        (let* ((l (number-sequence 1 1000)))
          (bench-multi
            :times 10000
            :forms (("cl-loop" (cl-loop for i in l maximize (1- i)))
                    ("loopy" (loopy (list i l) (max (1- i))))
                    ("mapcar and apply" (apply #'max (mapcar #'1- l)))
                    ("mapcar and cl-reduce" (cl-reduce #'max (mapcar #'1- l)))
                    ("mapcar and seq-reduce" (seq-reduce #'max (mapcar #'1- l) -1.0e+INF))
                    ("mapcar and -reduce" (-reduce #'max (mapcar #'1- l))))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">mapcar and apply</td>
    <td class="org-right">1.07</td>
    <td class="org-right">0.499009</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-right">1.34</td>
    <td class="org-right">0.535440</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapcar and -reduce</td>
    <td class="org-right">1.18</td>
    <td class="org-right">0.718134</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-right">1.46</td>
    <td class="org-right">0.848273</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapcar and cl-reduce</td>
    <td class="org-right">1.02</td>
    <td class="org-right">1.239439</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapcar and seq-reduce</td>
    <td class="org-right">slowest</td>
    <td class="org-right">1.261978</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>

-   `minimize`:
    
        (let* ((l (number-sequence 1 1000)))
          (bench-multi
            :times 10000
            :forms (("cl-loop" (cl-loop for i in l minimize (1- i)))
                    ("loopy" (loopy (list i l) (min (1- i))))
                    ("mapcar and apply" (apply #'min (mapcar #'1- l)))
                    ("mapcar and cl-reduce" (cl-reduce #'min (mapcar #'1- l)))
                    ("mapcar and seq-reduce" (seq-reduce #'min (mapcar #'1- l) +1.0e+INF))
                    ("mapcar and -reduce" (-reduce #'min (mapcar #'1- l))))))
    
    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    
    <col  class="org-right" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Form</th>
    <th scope="col" class="org-right">x faster than next</th>
    <th scope="col" class="org-right">Total runtime</th>
    <th scope="col" class="org-right"># of GCs</th>
    <th scope="col" class="org-right">Total GC runtime</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td class="org-left">mapcar and apply</td>
    <td class="org-right">1.06</td>
    <td class="org-right">0.501541</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">loopy</td>
    <td class="org-right">1.39</td>
    <td class="org-right">0.533328</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapcar and -reduce</td>
    <td class="org-right">1.15</td>
    <td class="org-right">0.741511</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">cl-loop</td>
    <td class="org-right">1.49</td>
    <td class="org-right">0.850181</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapcar and cl-reduce</td>
    <td class="org-right">1.02</td>
    <td class="org-right">1.262570</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    
    <tr>
    <td class="org-left">mapcar and seq-reduce</td>
    <td class="org-right">slowest</td>
    <td class="org-right">1.282561</td>
    <td class="org-right">0</td>
    <td class="org-right">0</td>
    </tr>
    </tbody>
    </table>


<a id="org4fb1a4d"></a>

## Destructuring

    (let ((alist (loopy (numbers n 0 1000)
                        (collect (cons n (+ n 2000))))))
      (bench-multi
        :times 10000
        :forms (("cl-loop" (cl-loop for (i . j) in alist collect (+ i j)))
                ("loopy" (loopy (list (i . j) alist) (collect (+ i j))))
                ("pcase-lambda" (mapcar (pcase-lambda (`(,i . ,j)) (+ i j)) alist))
                ("cl-function" (mapcar (cl-function (lambda ((i . j)) (+ i j))) alist))
                ("-lambda" (mapcar (-lambda ((i . j)) (+ i j)) alist)))))

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="org-left" />

<col  class="org-right" />

<col  class="org-right" />

<col  class="org-right" />

<col  class="org-right" />
</colgroup>
<thead>
<tr>
<th scope="col" class="org-left">Form</th>
<th scope="col" class="org-right">x faster than next</th>
<th scope="col" class="org-right">Total runtime</th>
<th scope="col" class="org-right"># of GCs</th>
<th scope="col" class="org-right">Total GC runtime</th>
</tr>
</thead>
<tbody>
<tr>
<td class="org-left">cl-loop</td>
<td class="org-right">1.01</td>
<td class="org-right">0.814436</td>
<td class="org-right">0</td>
<td class="org-right">0</td>
</tr>

<tr>
<td class="org-left">loopy</td>
<td class="org-right">2.31</td>
<td class="org-right">0.821378</td>
<td class="org-right">0</td>
<td class="org-right">0</td>
</tr>

<tr>
<td class="org-left">-lambda</td>
<td class="org-right">1.10</td>
<td class="org-right">1.900049</td>
<td class="org-right">0</td>
<td class="org-right">0</td>
</tr>

<tr>
<td class="org-left">pcase-lambda</td>
<td class="org-right">1.01</td>
<td class="org-right">2.082832</td>
<td class="org-right">0</td>
<td class="org-right">0</td>
</tr>

<tr>
<td class="org-left">cl-function</td>
<td class="org-right">slowest</td>
<td class="org-right">2.101464</td>
<td class="org-right">0</td>
<td class="org-right">0</td>
</tr>
</tbody>
</table>

