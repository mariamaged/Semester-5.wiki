# Chapter 7 - Time Complexity
> Even when a problem is decidable and thus computationally solvable **in principle**, it may not be solvable **in practice** if the solution requires an ordinate amount of time or memory.

## 7.1 MEASURING COMPLEXITY
> Take the language <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;=\{0^k1^k|k>=0\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;=\{0^k1^k|k>=0\}" title="\large A =\{0^k1^k|k>=0\}" /></a>.

> Obviously, A is a *decidable* language.

![enter image description here](https://lh3.googleusercontent.com/WUGVlQVafKfq7PqUuVph0-Sx97urkO0IG730hnTsQgMHd1UIZ30PvvK-U42zkraHNGEGC39VbMuk)\
&nbsp;
> We *analyze* the algorithm for TM <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> deciding *A* to determine how much time it uses.

- The `number of steps` that an `algorithm uses` on a `particular language` may depend on **several parameters**.
- For instance, if the input is a `graph` --> the number of steps may depend on:
  - The number of nodes.
  - The number of edges.
  - The maximum degree of the graph.
  - Some combination of these and/or some other factors.
-  For simplicity we compute the `running time` of an algorithm purely as a function of the `length of the string` representing the input and don't consider any other parameters.
- In **worst case analysis**, we consider the longest running time of all inputs of a particular length.
- In **average case analysis**, we consider the average of all the running times of inputs of a particular length.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/fQnO9V0aB7Jw4Le_QCzOjIXLGIj2Ic4gPyizhForHYGxXmDLE_BzrItGCvCuWrZlPBHTtFRXY2qB)

## BIG-O AND SMALL-O NOTATION
> Because the exact running time of an algorithm often is a complex expression, we usually just estimate it.

- In one `convenient form of estimation`, called **asymptotic analysis**, we seek to understand the running time of the algorithm when it is run on `large inputs`.
- We do so by considering only the `highest order term` of the expression for the running time of the algorithm, disregarding both the `coefficient of that term` and any `lower order terms`, because the highest order term dominates the other terms on large inputs.

#### Formal Definition
- The function <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f(n)&space;=&space;6n^3&space;&plus;&space;2n^2&space;&plus;&space;20n&space;&plus;&space;45" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f(n)&space;=&space;6n^3&space;&plus;&space;2n^2&space;&plus;&space;20n&space;&plus;&space;45" title="\large f(n) = 6n^3 + 2n^2 + 20n + 45" /></a> has four terms and the highest order term is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;6n^3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;6n^3" title="\large 6n^3" /></a>.
- Disregarding the coefficient 6, we say that *f* is asymptotically at most <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n^3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n^3" title="\large n^3" /></a>.
- The **asymptotic notation** or **big-O notation** for  describing this relationship is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f(n)&space;=&space;O(n^3)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f(n)&space;=&space;O(n^3)" title="\large f(n) = O(n^3)" /></a>.
- Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R^{&plus;}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R^{&plus;}" title="\large R^{+}" /></a> be the set of nonnegative real numbers.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/obEdwjAYcVMdOpvgUcSugFudmgcE9rm6bm5Kbtl8xPGq7OSr3RqePXQbikbgV4PRTWNM7-CPtziX)
#### Example 7.3
- Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f_1(n)&space;=&space;5n^3&space;&plus;&space;2n^2&space;&plus;&space;22n&space;&plus;&space;6" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f_1(n)&space;=&space;5n^3&space;&plus;&space;2n^2&space;&plus;&space;22n&space;&plus;&space;6" title="\large f_1(n) = 5n^3 + 2n^2 + 22n + 6" /></a>.
- Then, selecting the highest order term <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;5n^3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;5n^3" title="\large 5n^3" /></a> and disregarding its coefficient 5 gives <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f_1(n)&space;=&space;O(n^3)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f_1(n)&space;=&space;O(n^3)" title="\large f_1(n) = O(n^3)" /></a>.\
&nbsp;
 - Let's verify that this result satisfies the original definition.
 - We do so by letting:
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;c" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;c" title="\large c" /></a> = 6.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_0" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_0" title="\large n_0" /></a> = 10. 
   - Then, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;5n^3&space;&plus;&space;2n^2&space;&plus;&space;22n&space;&plus;&space;6&space;<=&space;6n^3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;5n^3&space;&plus;&space;2n^2&space;&plus;&space;22n&space;&plus;&space;6&space;<=&space;6n^3" title="\large 5n^3 + 2n^2 + 22n + 6 <= 6n^3" /></a> for every <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n&space;>=&space;10" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n&space;>=&space;10" title="\large n >= 10" /></a>.

#### Example 7.4
 - The big-O interacts with logarithms in a particular way.
 - Usually when we use logarithms we must specify the base, as in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;=&space;log_2n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;=&space;log_2n" title="\large x = log_2n" /></a>.
 - The base 2 here indicates that this equality is equivalent to the equality <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^x&space;=&space;n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^x&space;=&space;n" title="\large 2^x = n" /></a>.
 - Changing the value of the base *b* changes the value of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;log_bn" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;log_bn" title="\large log_bn" /></a> by a  constant factor, owing to the identity <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;log_bn&space;=&space;log_2n/log_2b" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;log_bn&space;=&space;log_2n/log_2b" title="\large log_bn = log_2n/log_2b" /></a>.
 - Thus, when we write <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f(n)&space;=&space;O(log(n))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f(n)&space;=&space;O(log(n))" title="\large f(n) = O(log(n))" /></a>, specifying the base is no longer necessary because we are suppressing constant factors anyways.
 - Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f_2(n)&space;=&space;3nlog_2(n)&space;&plus;&space;5nlog_2(log_2(n))&space;&plus;&space;2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f_2(n)&space;=&space;3nlog_2(n)&space;&plus;&space;5nlog_2(log_2(n))&space;&plus;&space;2" title="\large f_2(n) = 3nlog_2(n) + 5nlog_2(log_2(n)) + 2" /></a>.
 - In this case we have <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f_2(n)&space;=&space;O(nlog(n))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f_2(n)&space;=&space;O(nlog(n))" title="\large f_2(n) = O(nlog(n))" /></a> because <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;log(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;log(n)" title="\large log(n)" /></a> dominates <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;log(log(n))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;log(log(n))" title="\large log(log(n))" /></a>.

#### Other Big-O notation Remarks
 - Big-O notation also appears in arithmetic expressions such as the expression <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f(n)&space;=&space;O(n^2)&plus;&space;O(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f(n)&space;=&space;O(n^2)&plus;&space;O(n)" title="\large f(n) = O(n^2)+ O(n)" /></a>.
 - In that case each occurrence of of the  *O* symbol represents a different suppressed constant.
 - Because the <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;O(n^2)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;O(n^2)" title="\large O(n^2)" /></a> term dominates the <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;O(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;O(n)" title="\large O(n)" /></a> term, that expression is equivalent to <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f(n)&space;=&space;O(n^2)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f(n)&space;=&space;O(n^2)" title="\large f(n) = O(n^2)" /></a>.\
 &nbsp;
- When the O symbol occurs in an exponent, as in the expression <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f(n)&space;=&space;2^{O(n)}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f(n)&space;=&space;2^{O(n)}" title="\large f(n) = 2^{O(n)}" /></a>, the same idea applies.
 - This expression represents an upper bound of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^{cn}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^{cn}" title="\large 2^{cn}" /></a> for some c.  \
&nbsp;
 - The expression <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f(n)&space;=&space;2^{O(log(n))}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f(n)&space;=&space;2^{O(log(n))}" title="\large f(n) = 2^{O(log(n))}" /></a> occurs in some analyses.
 - Using the identity <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n&space;=&space;2^{log_2(n)}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n&space;=&space;2^{log_2(n)}" title="\large n = 2^{log_2(n)}" /></a> and thus that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n^c&space;=&space;2^{clog_2(n)}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n^c&space;=&space;2^{clog_2(n)}" title="\large n^c = 2^{clog_2(n)}" /></a>, we see that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^{O(log(n))}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^{O(log(n))}" title="\large 2^{O(log(n))}" /></a> represents an upper bound of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n^c" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n^c" title="\large n^c" /></a> for some c.\
 &nbsp;
  - Frequently, we derive bounds of the form <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n^c" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n^c" title="\large n^c" /></a> for **c** greater than **0**.
  - Such bounds are called ***polynomials bounds***.
  - Bounds of the form <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^{n^{\delta}}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^{n^{\delta}}" title="\large 2^{n^{\delta}}" /></a> are called **exponential bounds** when <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta" title="\large \delta" /></a> is a **real number** greater than **0**.\
 &nbsp;
  - Big-O notation has a companion ***small-o notation***.
     - Big-O notation says that one function is asymptotically *no more than* another.
     - To say that one function is asymptotically *less than* another we use small-o notation.
     - The difference between the big-O notation and the small O-notation is analogous to the difference between <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;<=" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;<=" title="\large <=" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;<" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;<" title="\large <" /></a>.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/X6wd1SvdMmV3uaAM1q8bIeMrXtpZWJkgJl-fK_M76WMRamjDYLEOAuHxYhboHWttZJJ_Y17xdzQF)

### ANALYZING ALGORITHMS
![enter image description here](https://lh3.googleusercontent.com/ac4u_XlN-Y2QPN3vqOq9Y4R2OBd4965uH0UD5vEcKBaea4JR5_DWbejVCCAbC_sn97BY5xCZ-h7m)
#### MACHINE M1
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> = "on input string w:
   1. Scan across the tape and *reject* if a *0* is found to the right of *1*.
   2. Repeat if both 0s and 1s remain on the tape:
     3. &nbsp;&nbsp;&nbsp;Scan across the tape, crossing off a single 0 and a single 1.
     4. If 0s still remain after all the 1s have been crossed off, or if 1s still remain after the 0s have been crossed off, *reject*. Otherwise, if neither 0s nor 1s remain on the tape, *accept*.
 - To analyze <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> we consider each of its stages **seperately**.
 - In **stage 1** -->
   -  the machine scans across the tape to verify that the input is of the form <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;0^*1^*" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;0^*1^*" title="\large 0^*1^*" /></a>.
   - This takes *n steps*.
   - Re-positioning the tape head at the left-hand end of the tape uses another *n* steps. 
   - Sot the total used in this stage is *2n* steps.
   - In big-O notation we say that this stage takes <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;O(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;O(n)" title="\large O(n)" /></a> steps.
   - Note that we didn't mention the re-positioning  of the tape head in the machine description.
   - Using asymptotic notation allows us to omit details of the machine description that affect the running time by a constant factor.
- In **stages 2 and 3** -->
  -  The machine repeatedly scans the tape and crosses off a 0 and 1 on each scan.
  - Each scan uses O(n) steps.
  - Because each scan `crosses off` **two symbols**, **at most n/2 scans**(integer division) can occur.
  - So the total time taken in stages 2 and 3 is <a href="https://www.codecogs.com/eqnedit.php?latex=(n/2)O(n)&space;=&space;O(n^2)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(n/2)O(n)&space;=&space;O(n^2)" title="(n/2)O(n) = O(n^2)" /></a>.
- In **stage 4** -->
  - The machine makes a single scan to decide whether to accept or reject.
  - The time taken in this stage is at most <a href="https://www.codecogs.com/eqnedit.php?latex=O(n)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(n)" title="O(n)" /></a>.
- Thus, the total time of <a href="https://www.codecogs.com/eqnedit.php?latex=M_1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_1" title="M_1" /></a> on an input of length n is <a href="https://www.codecogs.com/eqnedit.php?latex=O(n)&space;&plus;&space;O(n^2)&space;&plus;&space;O(n)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(n)&space;&plus;&space;O(n^2)&space;&plus;&space;O(n)" title="O(n) + O(n^2) + O(n)" /></a> or <a href="https://www.codecogs.com/eqnedit.php?latex=O(n^2)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(n^2)" title="O(n^2)" /></a>.\
&nbsp;
 - Recall the language <a href="https://www.codecogs.com/eqnedit.php?latex=\{0^k1^k|k>=0\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\{0^k1^k|k>=0\}" title="\{0^k1^k|k>=0\}" /></a>. The preceding analysis shows that <a href="https://www.codecogs.com/eqnedit.php?latex=A&space;\in&space;TIME(n^2)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A&space;\in&space;TIME(n^2)" title="A \in TIME(n^2)" /></a> because <a href="https://www.codecogs.com/eqnedit.php?latex=M_1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_1" title="M_1" /></a> decides A in time <a href="https://www.codecogs.com/eqnedit.php?latex=O(n^2)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(n^2)" title="O(n^2)" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=TIME(n^2)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?TIME(n^2)" title="TIME(n^2)" /></a> contains all languages that can be decided in <a href="https://www.codecogs.com/eqnedit.php?latex=O(n^2)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(n^2)" title="O(n^2)" /></a> time.

#### MACHINE M2
##### High-level description
- <a href="https://www.codecogs.com/eqnedit.php?latex=M_2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_2" title="M_2" /></a> on input string w:
   1. Scan across the tape and *reject* if a 0 is found to the right of 1.
   2. Repeat as long as some 0s and some 1s remain on the tape:
   3. &nbsp;&nbsp;&nbsp;Scan across the tape , checking whether the total number of 0s and 1s remaining is odd or even. If it is odd, *reject*.
   4. &nbsp;&nbsp;&nbsp;Scan again across the tape, crossing off every other 0 starting with the first 0, and then crossing off every other 1 starting with the first 1.
   5. If no 0s and no 1s remain on the tape, *accept*. Otherwise, *reject*.
##### Explanation
 - On every scan performed in stage 4: the remaining number of zeros or ones is `cut into half` and any `remainder` is `discarded`.
   - 13 --> 6 --> 3 --> 1 --> 0 (`integer division`).
 - The parities of zeros and ones in each scan:
   - odd --> even --> odd --> odd.
- For the sequence of parities found, if we replace the evens with 0s and odds with 1s and then reverse the sequence, we obtain 1101, the binary representation of 13, or the number of zeros and ones at the beginning.
- When stage 3 checks to determine that the total number of 0s and 1s is even, it actually is checking on the `agreement of the parity` of the 0s and with the parity of the 1s.
- If all parities agree, the binary representations of the numbers of 0s and 1s agree, and so the two numbers are equal.\
&nbsp;
 - To analyze the running time of <a href="https://www.codecogs.com/eqnedit.php?latex=M_2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_2" title="M_2" /></a>, we first observe that every stage takes <a href="https://www.codecogs.com/eqnedit.php?latex=O(n)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(n)" title="O(n)" /></a> time.
 - Stages 1 and 5 are executed once taking a total of <a href="https://www.codecogs.com/eqnedit.php?latex=O(n)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(n)" title="O(n)" /></a> time.
 - Stage 4 `crosses off` **at least half the 0s and 1s**, so **at most** <a href="https://www.codecogs.com/eqnedit.php?latex=1&space;&plus;&space;log_2(n)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?1&space;&plus;&space;log_2(n)" title="1 + log_2(n)" /></a> iterations of the repeat loop occur before all get crossed off.
   - Thus, the total time of stages 2,3 and 4 is <a href="https://www.codecogs.com/eqnedit.php?latex=O(n)[1&space;&plus;&space;log_2(n)]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(n)[1&space;&plus;&space;log_2(n)]" title="O(n)[1 + log_2(n)]" /></a>  --> <a href="https://www.codecogs.com/eqnedit.php?latex=O(nlog(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(nlog(n))" title="O(nlog(n))" /></a>.
   - The running time of <a href="https://www.codecogs.com/eqnedit.php?latex=M_2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_2" title="M_2" /></a> is <a href="https://www.codecogs.com/eqnedit.php?latex=O(n)&space;&plus;&space;O(nlog(n))&space;=&space;O(nlog(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(n)&space;&plus;&space;O(nlog(n))&space;=&space;O(nlog(n))" title="O(n) + O(nlog(n)) = O(nlog(n))" /></a>.\
 &nbsp;
  - The preceding analysis shows that <a href="https://www.codecogs.com/eqnedit.php?latex=A&space;\in&space;TIME(nlog(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A&space;\in&space;TIME(nlog(n))" title="A \in TIME(nlog(n))" /></a> because <a href="https://www.codecogs.com/eqnedit.php?latex=M_2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_2" title="M_2" /></a> decides <a href="https://www.codecogs.com/eqnedit.php?latex=A" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A" title="A" /></a> in <a href="https://www.codecogs.com/eqnedit.php?latex=O(nlog(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(nlog(n))" title="O(nlog(n))" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=TIME(nlog(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?TIME(nlog(n))" title="TIME(nlog(n))" /></a> contains all languages that can be decided in <a href="https://www.codecogs.com/eqnedit.php?latex=O(nlog(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(nlog(n))" title="O(nlog(n))" /></a> time.
  - This result cannot be improved on single tape turing machines. 
 > Any language that can be decided in <a href="https://www.codecogs.com/eqnedit.php?latex=o(nlog(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?o(nlog(n))" title="o(nlog(n))" /></a> time in a single tape Turing machine is **regular**.

#### MACHINE M3
 - <a href="https://www.codecogs.com/eqnedit.php?latex=M_3" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_3" title="M_3" /></a> on input string w:
  1. Scan across the tape and *reject* if a 0 is found to the right of 1.
  2. Scan across the 0s on tape 1 until the first 1. A the same time, copy the 0s into tape 2.
  3. Scan across the 1s on tape 1 until the end of the input. For each 1 read on tape 1, cross off a 0 on tape 2. If all 0s are crossed off before all the 1s are read, *reject*.
  4. If all the 0s have now been crossed off, *accept*. If any 0s remain, *reject*.\
&nbsp;
 - Each of the four steps uses O(n) steps, so the total running time is O(n) and this is **linear**.

## COMPLEXITY RELATIONSHIPS AMONG MODELS
### Multitape Turing Machine
### THEOREM
 - Let <a href="https://www.codecogs.com/eqnedit.php?latex=t(n)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?t(n)" title="t(n)" /></a> be a function, where <a href="https://www.codecogs.com/eqnedit.php?latex=t(n)&space;>=&space;n" target="_blank"><img src="https://latex.codecogs.com/gif.latex?t(n)&space;>=&space;n" title="t(n) >= n" /></a>. Then every <a href="https://www.codecogs.com/eqnedit.php?latex=t(n)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?t(n)" title="t(n)" /></a> time multitape Turing machine has an equivalent <a href="https://www.codecogs.com/eqnedit.php?latex=O(t^2(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(t^2(n))" title="O(t^2(n))" /></a> time single-tape Turing machine.

### PROOF IDEA
- We analyze the simulation to determine how much additional time it requires.
- We show that simulating each step of the multitape machine uses at most <a href="https://www.codecogs.com/eqnedit.php?latex=O(t(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(t(n))" title="O(t(n))" /></a> steps on the single- tape machine.
- Hence the **total time** is <a href="https://www.codecogs.com/eqnedit.php?latex=O(t^2(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(t^2(n))" title="O(t^2(n))" /></a>.

### PROOF 
 - Let M be a *k-tape* Turing machine that runs in t(n) time.
 - We construct *S*, a single-tape Turing machine that runs in <a href="https://www.codecogs.com/eqnedit.php?latex=O(t^2(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?O(t^2(n))" title="O(t^2(n))" /></a>.\
&nbsp;
 - Initially, *S* puts its tape into the format that represents all the tapes of *M* and then simulates *M* steps.
 - To simulate one step, *S* scans all the information stored on its tape to determine the symbols under *M* tapes' heads.
 - Then *S* makes another pass over its tape to update the tape contents and head positions.
 - If one of *M* heads moves rightward onto the previously unread portion of its tape, *S* must increase the amount of space allocated to this tape. It does so by shifting a portion of its own tape one cell to the right.\
&nbsp;
#### Analyzing the Simulation
 - For each `step` of *M*, machine *S* makes `two passes` over the **active portion** of its tape.
   - The first pass --> obtains the information necessary to determine the next move.
   - The second pass --> carries it out.
   - The length of the active portion of *S*'s tape determines how long *S* takes to scan it, so we must determine an upper bound on this length.
   - To do so we take the sum of the lengths of the active portions of *M*'s *k* tapes.
   - Each of these active portions has length **at most** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t(n)" title="\large t(n)" /></a> because *M* uses <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t(n)" title="\large t(n)" /></a> tape cells in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t(n)" title="\large t(n)" /></a> steps if the head moves rightward at every step and even fewer if a head ever moves leftward.
   - To simulate each of *M*'s steps, *S* performs two scans and possibly up to *k* rightward shifts.
   - Each uses <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;O(t(n))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;O(t(n))" title="\large O(t(n))" /></a> time, so the total time for *S* to simulate one of *M*'s steps is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;O(t(n))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;O(t(n))" title="\large O(t(n))" /></a>.
   - The initial stage, where *S* puts its tape into the proper format, uses <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;O(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;O(n)" title="\large O(n)" /></a> steps.
   - Afterwards, *S* simulates each of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t(n)" title="\large t(n)" /></a> steps of *M* using <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;O(t(n))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;O(t(n))" title="\large O(t(n))" /></a> steps, so this part of the simulation uses <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t(n)O(t(n))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t(n)O(t(n))" title="\large t(n)O(t(n))" /></a> = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;O(t^2(n))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;O(t^2(n))" title="\large O(t^2(n))" /></a> steps.
   - Therefore the entire simulation takes <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;O(t^2(n))&space;&plus;&space;O(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;O(t^2(n))&space;&plus;&space;O(n)" title="\large O(t^2(n)) + O(n)" /></a> steps.
   - We have assumed that t(n) >= n ( which is a reasonable assumption because *M* could not even read the entire input in less time).
   - Therefore the running time of *S* is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;O(t^2(n))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;O(t^2(n))" title="\large O(t^2(n))" /></a> and the proof is complete.

### Non-deterministic Turing Machine
> Recall that a non-deterministic Turing machine is a decider if all its `computation branches` halt on all inputs.

![enter image description here](https://lh3.googleusercontent.com/Q0SYVFshmFau1m_6s4COV51BEwgJjeMFDkM3j6ot9g8OB-Nt-1uh4UEaljX92jYaCi_hwvRN6B-U)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/mqpAyyg1kDUQvSH4UVs2MIsAdL99DK7-7w-M1SR6KB-1rFRaWJnMSl6RMppvUC-DzlS2aDhtGBJ4)
### THEOREM
 - Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t(n)" title="\large t(n)" /></a> be a function, where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t(n)>=n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t(n)>=n" title="\large t(n)>=n" /></a>.
 - Then every non-deterministic single-tape Turing machine has an `equivalent` <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^{O(t(n))}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^{O(t(n))}" title="\large 2^{O(t(n))}" /></a> deterministic single-tape Turing machine .

### PROOF
- Let *N* be a non-deterministic single-tape TM running in `t(n) time`.
- We construct *D*, a deterministic  TM that simulates *N* as in the proof of Theorem 3.16 by searching *N*'s non-deterministic computation tree.\
&nbsp;
 - On an input of length *n*, every `branch` of *N*'s `nondeterministic computation` has length **at most** t(n).
 - Every node in the tree can have at most *b* children, where *b* is the maximum number of legal choices given by *N*'s transition function.
 - Thus the **total number of leaves** in the tree is **at most** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;b^{t(n)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;b^{t(n)}" title="b^{t(n)}" /></a>.\
&nbsp;
 - The simulation proceeds by exploring this tree breadth first. In other words, it visits all nodes at depth *d* before going on to any of the nodes at depth *d+1* .
 - The algorithm given in the proof of Theorem 3.16 inefficiently starts at the root and travels down to a node whenever it visits that node, but eliminating this efficiency doesn't alter the statement of the current theorem.
 - The **total number of nodes** in the tree is less than twice the maximum number of leaves, so we bound it by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;O(b^{t(n)})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;O(b^{t(n)})" title="O(b^{t(n)})" /></a>.
 - The time for starting from the root and traveling down to a node is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;O(t(n))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;O(t(n))" title="O(t(n))" /></a>.
 - Therefore the running time of *D* is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;O(t(n)*b^{t(n)})&space;=&space;2^{O(t(n))}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;O(t(n)*b^{t(n)})&space;=&space;2^{O(t(n))}" title="O(t(n)*b^{t(n)}) = 2^{O(t(n))}" /></a>.
 - As described in Theorem 3.16, the TM *D* has three tapes.
 - Converting to a single-tape TM at most squares the running time, by Theorem 7.8.
 - Thus, the running time of the single-tape simulator is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;(2^{O(t(n))})^2&space;=&space;2^{O(2t(n))}&space;=&space;2^{O(t(n))}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;(2^{O(t(n))})^2&space;=&space;2^{O(2t(n))}&space;=&space;2^{O(t(n))}" title="(2^{O(t(n))})^2 = 2^{O(2t(n))} = 2^{O(t(n))}" /></a> and the theorem is proved. 

## THE CLASS P
> In theorem 7.8, we demonstrated at most a square or *polynomial* difference between the time complexity of problems measured on deterministic single-tape and multitape Turing machine.

> In theorem 7.11, we showed at most an *exponential* difference between the time complexity of problems measured on deterministic and non-deterministic Turing machines.

 - Exponential time algorithms typically arise when we solve problems by exhaustively searching through a space of solutions, called ***brute-force search***.
 - For example, one way to factor a number into its constituent primes is to search through all potential divisors.
 - The size of the search space is exponential, so this search uses exponential time.
 - Sometimes, brute-force search may be avoided through a deeper understanding of a problem, which may reveal a polynomial time algorithm of greater utility.
 
![enter image description here](https://lh3.googleusercontent.com/LlFB6DrD2Tj45imd-o8zJAH0f0VtvbRzq9puFi0JoSdFyrdBqvzUDyTFvEGvHHOmnBet9wGXwRtk)

 - The class P plays a central role in our theory and is important because:
1. P is `invariant` for all ***models of computation*** that are `polynomially equivalent` to the `deterministic single-tape Turing machine`.
2. P roughly corresponds to the `class of problems` that are `realistically solvable on a computer`.

### EXAMPLES OF PROBLEMS IN P 
- We describe algorithms with numbered stages.
- The notion of a stage of an algorithm is analogous to a step of a Turing machine, though of course, implementing one stage of an algorithm on a Turing machine, in general, will require many Turing machine steps.\
&nbsp;
 - When we analyze an algorithm to show that it runs in polynomial time, we need to do two things:
   1. Give a polynomial upper bound on the number of stages that the algorithm uses when it runs on input of length `n`.
   2. Examine the individual stages in the description of the algorithm to be sure that each can be implemented in polynomial time on a reasonable deterministic model.
   3. When both tasks have been completed, we can conclude that the algorithm runs in polynomial time because we have demonstrated that it runs for a polynomial number of stages, each of which can be done in polynomial time, and the composition of polynomials is a polynomial.
 - A reasonable encoding method is one that allows for polynomial time encoding and decoding of objects into natural internal representations or into other reasonable encodings.
   - Familiar encoding methods for graphs, automata, and the like are reasonable.
   - Unary notation for encoding numbers isn't reasonable because it is **exponentially larger** than truly reasonable encodings, such as base *k* notation for any k>=2.
   - One reasonable encoding of a graph is a list of nodes and the list of edges.
   - Another is the **adjacency matrix**, where the `(i, j)th` entry is **1** if there is an edge from node i to node j and **0** if not.
   - When we analyze algorithms on graphs, the running time may be computed in terms of the `number of nodes` instead of the `size of the graph representation`.
   - In reasonable graph representations, the size of the representation is a polynomial in the number of nodes.
   - Thus, if we analyze an algorithm and show that its running time is polynomial (or exponential), we know that it is polynomial (or exponential) in the size of the input.

## PATH Problem
 - The *PATH* is to determine whether a directed path exists from *s* to *t*.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/kezgEN6NixRwrWNexiCSj-FkkBLZddh6NP0YgPcxhEvvUKumtPO5fPYYDZ05vUMjqEWhSRA_KY-3)

#### THOEREM
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;PATH&space;\in&space;P" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;PATH&space;\in&space;P" title="PATH \in P" /></a>.
#### PROOF IDEA
 - We prove this theorem by by presenting a polynomial time algorithm that decides PATH.\
&nbsp;
 - A **brute-force** algorithm for PATH proceeds by examining `all potential paths` in *G* and determining whether any is a `directed path` from *s* to *t*.
    - A potential path is a `sequence` of `nodes` in *G* having a length of at most *m*, where m is the number of nodes in *G*.
   - If any directed path exists from s to t, one having a length of most *m* exists because repeating a node never is necessary.
    - The number of such paths is roughly <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;m^m" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;m^m" title="m^m" /></a>, which is exponential in the number of nodes in *G*.
    - Therefore this brute force algorithm uses **exponential time**.

### PROOF
- A polynomial time algorithm *M* for *PATH* operates as follows:
- M = "On input <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;<G,&space;s,&space;t>" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;<G,&space;s,&space;t>" title="<G, s, t>" /></a> where *G* is an undirected graph with nodes s and t:
  1. Place a mark on node s.
  2. Repeat the following until no additional nodes are marked:
  3. &nbsp;&nbsp;&nbsp;Scan all the edges of *G*. If an edge (a,b) is found going from a marked node *a* to an unmarked node *b*, mark the node b.
  4. If *t* is marked, *accept*. Otherwise, *reject*.

- **Analyzing the algorithm:** 
  - Stages 1 and 4 are executed ony once.
  - Stage 3 is executed at most *m* times because each time except the last it marks an additional node in *G*.
  - Thus the total number of stages used is at most m + 1 + 1, giving a polynomial in the size of *G*.
  - Stages 1 and 4 of *M* are easily implemented in polynomial time on any reasonable deterministic model.
  - Stage 3 involves a scan of the input and a test of whether certain nodes are marked, which is also easily implemented in polynomial time.
  - Hence *M* is a polynomial time algorithm for *PATH*.

## RELPRIME Problem
- Two numbers are relatively prime if *1* is the `largest integer` that `evenly divides` them.
> For example, 10 and 21 are relatively prime, even though neither of them is a prime number by itself, whereas 10 and 22 are not relatively prime because both are divisible by 2. 

 - Let *RELPRIME* be the problem of testing whether two numbers are relatively prime.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/fsezijUVuPdg5zvoBzRUFoUdUmpF9pUlHY1QhdSVKoR2aSY7d8CNdcE6Hv_jWW44HcF2X_yTN9RR)

### THEOREM
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;RELPRIME&space;\in&space;P" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;RELPRIME&space;\in&space;P" title="RELPRIME \in P" /></a>.
### PROOF IDEA
 - One algorithm that solves this problem searches through all possible divisors of both numbers and accepts if none are greater than `1`.
 - However, the magnitude of a number represented in binary, or in any other base *k* for k>=2, is exponential in the length of its representation.
 - Therefore this brute force algorithm searches through an `exponential number` of `potential divisors` and has an `exponential running time`.\
&nbsp;
 - Instead, we solve this problem with an ancient numerical procedure, called the ***Euclidean algorithm***, for computing the greatest common divisor.
 - The **greatest common divisor** --> of natural numbers *x* and *y*, written gcd(x,y) is the `largest integer` that `evenly divides` both x and y.
 - It uses the *mod* function, where x mod y is the remainder after the integer division of x by y.

### PROOF
 - E = "On input <x,y>, where x and y are natural numbers in binary:
   1. Repeat until y=0:
   2. &nbsp;&nbsp;&nbsp;Assign <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;x&space;\leftarrow&space;x$&space;mod&space;$y" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;x&space;\leftarrow&space;x$&space;mod&space;$y" title="x \leftarrow x$ mod $y" /></a>.
   3. &nbsp;&nbsp;&nbsp;Exchange x and y.
   4. Output x. 
 - Algorithm *R* solves *RELPRIME* using *E* as a subroutine.
 - R  = "On input <x,y>, where x and y are natural numbers in binary:
1. Run E on <x,y>.
2. If the result is 1, *accept*.  Otherwise, *reject*.

 - Clearly, if *E* runs in polynomial time, so does *R* and hence we only need to check E for correctness and time.
 - Every execution of **stage 2** (except possibly **the first**), cuts the value of *x* by at least half.
 - After stage 2 is executed, x<y because of the nature of the mod function.
 - After stage 3, x>y because the two have been exchanged.
 - The values of x and y are exchanged every time stage 3 is executed, so each of the original values of x and y are reduced by at least half of their original values every other time through the loop.
 - Thus the maximum number of times that stages 2 and 3 are executed is the lesser of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;2log_2(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;2log_2(x)" title="2log_2(x)" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;2log_2(y)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;2log_2(y)" title="2log_2(y)" /></a>.
 - These logarithms are proportional to the length of the representation, giving the number of stages executed as O(n).
 - Each stage of E uses only polynomial time, so the total running time is polynomial.

## THE CLASS NP
> Why have we been unsuccessful in finding polynomial time algorithms for many problems that use brute-force search?
 - Perhaps these problems have, as yet undiscovered, polynomial time algorithms that rest on `unknown principles`.
 - They may be `intrinsically difficult`.
### Hamiltonian Path Problem
 - A ***hamiltonian path*** in a `directed graph` is a `directed path` that goes through `each node` `exactly once`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/i_NxdfBGym5tyOQpSn01Eq4FdgcamAVWziElLjUvOp8RguGerABZw5EoVxzCmhJAXp8mpn5IYcpc)\
&nbsp;
 - We can easily obtain an exponential time algorithm for the HAMPATH problem by modifying the brute force algorithm for *PATH* given in theorem 7.14.
 - We need only add a check that to verify that the potential path is a Hamiltonian.\
 &nbsp;
 - The *HAMPATH* problem does have a feature called **polynomial verifiability**.
 - Even though we don't know of a fast(i.e., polynomial time) way to determine whether a graph has a Hamiltonian path, if such a path were discovered somehow (perhaps using the exponential time algorithm), we could easily convince someone else of its existence, simply by presenting it.
 - In other words, *verifying* the existence of a Hamiltonian path may be much easier than *determining* its existence.\
 &nbsp;
  - Another polynomially verifiable problem is **compositeness**.
  - **Composite number:** a natural number that is the product of integers larger than 1 (not a prime number).\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/51BQpC3D_-N5qJOF0LWRrw6bdsuIrccGCRRuddByeY63uv7tvF5v2xkSR-YlMXV3oUTZHEAFizaT)\
 &nbsp;
  - We can easily verify that a number is composite - all that is needed is a divisor of that number.
  - Recently, a polynomial time algorithm for testing whether a number is prime or composite was discovered, but it is considerably more complicated than the preceding method for verifying compositeness.\
 &nbsp;
  - Some problems may not be polynomially verifiable 
  - For example, take <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\bar{HAMPATH}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\bar{HAMPATH}" title="\large \bar{HAMPATH}" /></a>, the complement of the HAMPATH problem.
  - Even if we could determine (somehow) that a graph did *not* have a Hamiltonian path, we don't know of a way for some else to verify its nonexistence without using the same exponential time algorithm for making the determination in the first place.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/6fC3GXYjxb0yBDCmR8eSTMiOqnlHIUmx5zaBLcEnvdAcIw9J7Db3chNQCFuSI_9_fHx5k7wGCMMj)\
&nbsp;
 - A **verifier** uses `additional information`, represented by the symbol *c*, to verify that a string *w* is a member of *A*.
   - This information is called a **certifiacate**, or **proof** of membership in A.
   - Observe that for polynomial verifiers, the certificate has polynomial length (in the length of *w*) because that's all the verifier can access in its time bound.
   - For the *HAMPTAH* problem, a certificate for a string <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;<G,&space;s&space;,t>&space;\in&space;HAMPATH" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;<G,&space;s&space;,t>&space;\in&space;HAMPATH" title="\large <G, s ,t> \in HAMPATH" /></a> simply is the Hamiltonian path from *s* to *t*.
   - For the *COMPOSITES* problem, a certificate for the composite number *x* simply is one of its divisors.
   - In both cases the verifier can check in polynomial time that the input is in the language when it is given the certificate.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/qWiR9bKttkd5S6BgQm1uenEDD8V8RXTFnkg6g98va-9u7zLA-I6aONiRU_Lxyh15_DFNfHVl8-Au)
 - The class NP is important because it contains many problems of practical interest.
 - Both *HAMPATH* and *Composites* are members of **NP**.
 - *Composites* is also a member of ***P*** which is a `subset` of ***NP***.
 - The term *NP* comes from ***nondeterministic polynomial time*** and is derived from an alternative characterization by using **nondeterministic polynomial time Turing machines**.\
&nbsp;
 -  The following is a nondeterministic Turing Machine that decides the *HAMPATH* problem in nondeterministic polynomial time.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N_1" title="\large N_1" /></a> = "On input <G, s, t>, where G is a directed graph with nodes *s* and *t*:
    1. Write a list of *m* number <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;p_1,...,p_m" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;p_1,...,p_m" title="\large p_1,...,p_m" /></a>, where m is the number of nodes in *G*. Each number in the list is nondeterministically selected to be between 1 and *m*.
    2. Check for repetitions in the list. If any are founds, *reject*.
    3. Check whether <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;s&space;=&space;p_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;s&space;=&space;p_1" title="\large s = p_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t&space;=&space;p_m" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t&space;=&space;p_m" title="\large t = p_m" /></a> . If either fail, *reject*.
    4. For each *i* between 1 and m-1, check whether <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(p_i,&space;p_{i&plus;1})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(p_i,&space;p_{i&plus;1})" title="\large (p_i, p_{i+1})" /></a> is an edge of *G*. If they are not, *reject*. Otherwise, all tests have been passed, so *accept*.\
&nbsp;
 - In **stage 1**, the non-deterministic selection clearly runs in polynomial time.
 - In **stages 2 and 3**, each part is a simple check, so together they run in polynomial time.
 - **Stage 4** also clearly runs in polynomial time.

### THEOREM 7.20
- A language is NP iff it is decided by some non-deterministic polynomial time Turing machine.
### PROOF IDEA
- We show how to convert a polynomial time verifier to an equivalent polynomial time NTM and vice versa.
- The NTM simulates the verifier by `guessing the certificate`.
- The verifier simulates the NTM by using the accepting branch as the certificate.

### PROOF
- For the forward direction of the theorem, let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;A&space;\in&space;NP" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;A&space;\in&space;NP" title="A \in NP" /></a> and show that A is decided by a polynomial time NTM *N*.
- Let *V* be the polynomial time verifier for *A* that exists by the definition of NP.
- Assume that *V* is a TM that runs in time <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;n^k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;n^k" title="n^k" /></a> and construct *N* as follows:\
&nbsp;
- N = "On input *w* of length *n*:
   1. Non-deterministically select string *c* of length at most <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;n^k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;n^k" title="n^k" /></a>.
   2. Run *V* on input <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;<w,&space;c>" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;<w,&space;c>" title="<w, c>" /></a>.
   3. If *V* accepts, *accept*; otherwise, *reject*.
 - To prove the other direction of the theorem, assume that *A* is decided by a polynomial time NTM *N* and construct a polynomial time verifier *V* as follows:\
&nbsp;
 - V = "On input <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;<w,&space;c>" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;<w,&space;c>" title="<w, c>" /></a>, where *w* and *c* are strings:
   1. Simulate *N* on input *w*, treating each symbol of *c* as a description of the nondeterministic choice to make at each step
   2. If this branch of *N*'s computation accepts, *accept*;otherwise, *reject*.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/LpYBxr6L5nHjXMfuSeeAKWymb20uTfQeCNMwBjFy_7zu_UxNjt2Qd3Wv3mdhQIlkDGi9BY3ZSO8O)

### COROLLARY


- The class NP is insensitive to the choice of reasonable nondeterministic computational model because all such models are polynomially equivalent. 

### EXAMPLES OF PROBLEMS IN NP
- **Clique** in an undirected graph is a `subgraph` wherein every two nodes are connected by an edge. 
   - A **k-clique** is a clique that contains `k` nodes.\
  &nbsp;
    ![enter image description here](https://lh3.googleusercontent.com/rTIvMfLvmJhUB0YQwdyuXe-qTdost_7z_0KzLkst7Ilakc-DagT-FLucB_rOp99g0PrIcNkDH2IA)
- The clique problem is to determine whether a graph contains a clique of **specified size**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/KeLo6vn3_2rcRV-32J-ndpaR737IweOyHmYx_pSD_eETHXwLXa2oQoYLLIih5Npb1pP4XyBRgxz0)

### THEOREM
 - *CLIQUE* is in NP.
### PROOF IDEA
- The clique is the certificate.
### PROOF
 - The following is a verifier *V* for *CLIQUE*.
 - V = "On input <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;<<G,&space;k>,c>" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;<<G,&space;k>,c>" title="<<G, k>,c>" /></a>:
 1. Test whether *c* is a set of *k* nodes in *G*.
 2. Test whether *G* contains all edges connecting nodes in c.
 3. If both pass, accept; otherwise, reject.

### ALTERNATIVE PROOF
 - N = "On input <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;<G,&space;k>" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;<G,&space;k>" title="<G, k>" /></a>, where *G* is a graph:
   1. Nondeterministically select a subset *c* of *k* nodes of G.
   2. Test whether *G* contains all edges connecting nodes in *c*.
   3. If yes, *accept*; otherwise,*reject*.

### SUBSET-SUM PROBLEM 
- We have a collection of numbers <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;x_1,...,x_k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;x_1,...,x_k" title="x_1,...,x_k" /></a>, and a target number *t*.
- We want to determine whether the collection contains a subcollection that adds up to t.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/0u-NGgVGK5j5B92f7GrlgU1rl1DdelufwqbTAH4UyfWi0Y4HtMawfwQJSjWy7ZxIqoDA6idSBI1W)\
&nbsp;
 - For example, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;<\{4,11,16,21,27\},25>&space;\in&space;SUBSET-SUM" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;<\{4,11,16,21,27\},25>&space;\in&space;SUBSET-SUM" title="<\{4,11,16,21,27\},25> \in SUBSET-SUM" /></a> because 4 + 21 = 25.
 - Note that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\{x_1,...,x_k\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\{x_1,...,x_k\}" title="\{x_1,...,x_k\}" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\{y_1,...,y_k\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\{y_1,...,y_k\}" title="\{y_1,...,y_k\}" /></a> are considered to be **multisets** and so **allow repetition of elements**.

### THEOREM
 - *SUBSET-SUM* is in *NP*.
### PROOF IDEA
 - The subset is the certificate.
### PROOF
 - The following is a verifier *V* for *SUBSET-SUM*.
 - V = "On input <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;<<S,t>,c>" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;<<S,t>,c>" title="<<S,t>,c>" /></a>:
   1. Test whether *c* is a collection of numbers that sum up to *t*.
   2. Test whether *S* contains all the numbers in *c*.
   3. If both pass, *accept"; otherwise, *reject*.
### ALTERNATIVE PROOF
- We can also prove this theorem by giving a nondeterministic polynomial time Turing machine for *SUBSET-SUM* as follows:
- N = "On input <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;<S,t>" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;<S,t>" title="<S,t>" /></a>:
1. Nondeterministically select a subset *c* of the numbers in *S*.
2. Test whether *c* is a collection of numbers that sum to *t*.
3. If the test passes, *accept*; otherwise, *reject*.
