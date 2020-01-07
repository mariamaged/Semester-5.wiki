## Generating Functions
> Suppose that we have a problem whose answer is a sequence of numbers <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;a_{0},&space;a_{1},&space;a_{2},&space;..&space;.." target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;a_{0},&space;a_{1},&space;a_{2},&space;..&space;.." title="\large a_{0}, a_{1}, a_{2}, .. .." /></a>

> A simple formula for <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;a_{n}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;a_{n}" title="\large a_{n}" /></a> would be the that could be hoped for.

 - If we find that <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;a_{n}&space;=&space;n^2&space;&plus;&space;3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;a_{n}&space;=&space;n^2&space;&plus;&space;3" title="\large a_{n} = n^2 + 3" /></a> for <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;n&space;=&space;0,1,2,...." target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;n&space;=&space;0,1,2,...." title="\large n = 0,1,2,...." /></a>, then there is no doubt that we have `'answered'` the question.
 - **BUT**, what if there isn't any simple formula for the members of the unknown sequence.
    - Suppose the unknown sequence is 2, 3, 5, 7, 11, 13, 17, 19, .... where <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;a_{n}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;a_{n}" title="\large a_{n}" /></a> is the `prime number`.
    - Then, it would be unreasonable to expect any kind of a simple formula.\
  &nbsp;
   - **Generating functions:** Although giving a simple formula for the members of the sequence may be out of question, we might be able to give a `simple formula` for the **`sum of a power series, whose coefficients are the sequence that we are looking for.`**

#### Fibonacci Numbers Example
![enter image description here](https://lh3.googleusercontent.com/YbOi_XoPXYv_WrRw0bb6mbrgyVWa4naw9SBh1gVhAY8XV7zuhqnEdPeo_HUJF7PNM_MUV4b92swg)
 - The sequence is <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;<0,1,1,2,3,5,8,13,21,34,...>" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;<0,1,1,2,3,5,8,13,21,34,...>" title="\large <0,1,1,2,3,5,8,13,21,34,...>" /></a>.
 - The nth Fibonacci number, <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;F_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;F_n" title="\large F_n" /></a>, is the **coefficient** of <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;x^n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;x^n" title="\large x^n" /></a> in the expansion of the function <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\frac{x}{1-x-x^2}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\frac{x}{1-x-x^2}" title="\large \frac{x}{1-x-x^2}" /></a> as **power series** about the origin.

#### Generating functions Answers Usages
 - **(a)** Find an `exact formula` for the members of your sequence.
 - **(b)** Find a recurrence formula.
    - Most often generating functions arise from recurrence formulas.
    - Sometimes, however, from the generating function you will find a new recurrence formula, not the one you started with, that gives new insights into the nature of your sequence.
  - **(c)** Find `averages` and other `statistical properties` of your sequence.
  - **(d)** Find asymptotic formulas for your sequence.
     - Instead of looking for an *exact* formula, which might be out of question, we look for an *approximate* formula.
     - **Prime Number Theorem:** states that the nth prime is *approximately*  <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;nlog(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;nlog(n)" title="\large nlog(n)" /></a> when n is large.
 - **(e)** Prove unimodality, convexity, etc.
    - A sequence is called ***uni-modal*** if it increases steadily at first, and then decreases steadily.
    - Many `combinatorial` sequences are unimodal, and a variety of methods are available for proving such theorems.
 - **(f)** Prove identities.
     - Many, many identities are known in combinatorics and elsewhere in mathematics.
     - The identities we refer to are those in which a certain formula is asserted to be `equal` to another formula for `stated values` of the `free variable(s)`.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/SWG-If7HWRnH-AwTUGIPsdV1ys8Ih4Md6Xn8uRNutmun0hTfN7QlTZVkAfrR1VxinZ_6x5b9NCgT)

#### Example 1 - (1.1.1) - Two Term Recurrence Formula
 - Recurrence Formula:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/rT8y-LFvUMtX76I6Kwio701oYHibPtGqO7ax7bAy4LVQA4t8igqLLhjM_tMbNAFf84RfiWVGffIu)
 - Sequence:\
&nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;<0,1,3,7,15,31,....>" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;<0,1,3,7,15,31,....>" title="\large <0,1,3,7,15,31,....>" /></a>
1. Let's find the generating function: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A(x)&space;=&space;\sum_{n>=0}a_nx^n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A(x)&space;=&space;\sum_{n>=0}a_nx^n" title="\large A(x) = \sum_{n>=0}a_nx^n" /></a>.
2. To find A(x), `multiply both sides of the recurrence relation` (1.1.1) by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x^n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x^n" title="\large x^n" /></a> and sum over the values of n for which the **recurrence** is **valid**, namely, over n>=0.
3. Then try to relate these sums to the unknown generating function A(x). Note that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;a_0" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;a_0" title="\large a_0" /></a> is equal to 0 in this problem. Also note that we used the famous `geometric series evaluation` <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sum_{n>=0}x^n&space;=&space;\frac{1}{1-x}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sum_{n>=0}x^n&space;=&space;\frac{1}{1-x}" title="\large \sum_{n>=0}x^n = \frac{1}{1-x}" /></a> which is valid for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;|x|<1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;|x|<1" title="\large |x|<1" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/BlX8gFgxAK4Xfup1j3-czqitPvmQifVOvuImJg9NBLEuN8xa-pircAbxi6rwVCHPPKBcLqbtoTgz)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/W-SfKdEkwkYtLKdNrHAvR74x4zWoXAUp1iuxD0nZN67-7p2MrUV3UM7AaunFxADLZuOMy9x2mRVx)
4. If we equate the results of operating on the two sides of (1.1.1), we find that:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/UGnkOFcvEtxhXf4BfYrxMvqY88qbeuS7Ac_3y69GWgGgQ33R3BZkHyniEG9musrfmlcuUrQBvIV5)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/4VeRtRRoeZ_hx92FGsil0fdMybYZhk7IWjuoyhOtG3HbQU7gU7FZEw_haTI3To0WGjE2CHJoJ5Zc)
 - This is the generating function for the problem.
 - The unknown numbers <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;a_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;a_n" title="\large a_n" /></a> id the coefficient of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x^n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x^n" title="\large x^n" /></a> in the series expansion of the above A(x).
