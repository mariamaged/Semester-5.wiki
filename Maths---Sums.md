# Sums - Series
## 2.1 NOTATION
 - In chapter 1, we encountered the sum of `first n integers` --> <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;1&space;&plus;&space;2&space;&plus;&space;3&space;&plus;&space;....&space;&plus;&space;(n-1)&space;&plus;&space;n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;1&space;&plus;&space;2&space;&plus;&space;3&space;&plus;&space;....&space;&plus;&space;(n-1)&space;&plus;&space;n" title="\large 1 + 2 + 3 + .... + (n-1) + n" /></a> --> <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;1&space;&plus;&space;2&space;&plus;&space;....&space;&plus;&space;n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;1&space;&plus;&space;2&space;&plus;&space;....&space;&plus;&space;n" title="\large 1 + 2 + .... + n" /></a> --> <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;1&space;&plus;&space;....&space;&plus;&space;n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;1&space;&plus;&space;....&space;&plus;&space;n" title="\large 1 + .... + n" /></a>.
 - The '....' in such formulas tells us to complete the `pattern` established by the surrounding terms.
 - We'll be working with with sums of the general form:\
&nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;a_1&space;&plus;&space;a_2&space;&plus;&space;....&space;&plus;&space;a_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;a_1&space;&plus;&space;a_2&space;&plus;&space;....&space;&plus;&space;a_n" title="\large a_1 + a_2 + .... + a_n" /></a>\
Where <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;a_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;a_k" title="\large a_k" /></a> is a is a number that has been defined somehow.
 - Each element <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;a_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;a_k" title="\large a_k" /></a> of a sum is called a **term**.
 - The terms are often specified implicitly as formulas that follow a readily perceived pattern, and in such cases we must sometimes follow write them in an `expanded form` so that the meaning is clear.
 - For example, if <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;1&space;&plus;&space;2&space;&plus;&space;....&space;&plus;&space;2^{n-1}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;1&space;&plus;&space;2&space;&plus;&space;....&space;&plus;&space;2^{n-1}" title="\large 1 + 2 + .... + 2^{n-1}" /></a> is supposed to denote the sum of terms, not of <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;2^{n-1}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;2^{n-1}" title="\large 2^{n-1}" /></a>, we should write it more explicitly as <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;2^0&space;&plus;&space;2^1&space;&plus;&space;....&space;&plus;2^{n-1}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;2^0&space;&plus;&space;2^1&space;&plus;&space;....&space;&plus;2^{n-1}" title="\large 2^0 + 2^1 + .... +2^{n-1}" /></a>.\
&nbsp;
#### Sigma Notation
##### Delimited Form
<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\sum_{k=1}^{n}a_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\sum_{k=1}^{n}a_k" title="\large \sum_{k=1}^{n}a_k" /></a>\
&nbsp;
##### Generalized Form
<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\sum_{1<=k<=n}a_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\sum_{1<=k<=n}a_k" title="\large \sum_{1<=k<=n}a_k" /></a>
 - It uses the Greek letter <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\Sigma" title="\large \Sigma" /></a> (upper-case Sigma).
 - This notation tells us to include in the sum precisely those terms <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;a_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;a_k" title="\large a_k" /></a> whose index k is an integer that lies between the `lower and upper limits` 1 and n, `inclusive`.
 - Incidentally, the quantity after <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\Sigma" title="\large \Sigma" /></a> is called the **summand**.
 - The generalized form is more useful than  the delimited form: We simply write one ***or more*** conditions under the <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\Sigma" title="\large \Sigma" /></a> to specify the set of indices over which the summation should take place.

#### Example for generalized vs delimited
 - **Generalized:**\
 &nbsp;
 <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\sum_{\underset{k&space;odd}{1<=k<100}}k^2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\sum_{\underset{k&space;odd}{1<=k<100}}k^2" title="\large \sum_{\underset{k odd}{1<=k<100}}k^2" /></a>
  - **Delimited (More cubersome and less clear):**\
 &nbsp;
 <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\sum_{k&space;=&space;0}^{49}(2k&plus;1)^2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\sum_{k&space;=&space;0}^{49}(2k&plus;1)^2" title="\large \sum_{k = 0}^{49}(2k+1)^2" /></a>\
&nbsp;
 - **Generalized:**\
&nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\sum_{\underset{p&space;prime&space;number}{p<=N}}\frac{1}{p}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\sum_{\underset{p&space;prime&space;number}{p<=N}}\frac{1}{p}" title="\large \sum_{\underset{p prime number}{p<=N}}\frac{1}{p}" /></a>
 - **Delimited (where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\pi(N)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\pi(N)" title="\large \pi(N)" /></a> is the number of primes number under N and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;p_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;p_k" title="\large p_k" /></a> is the k-th prime number):**\
 &nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\sum_{k=1}^{\pi(N)}\frac{1}{p_k}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\sum_{k=1}^{\pi(N)}\frac{1}{p_k}" title="\large \sum_{k=1}^{\pi(N)}\frac{1}{p_k}" /></a>

### Manipulation with Generalized Sum
 - The biggest advantage of general Sigma notation is that we can manipulate it `more easily` than the delimited form.
 - For example, if we want to change the index variable *k* to *k+1*.
    - **Generalized form:** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sum_{1<=k<=n}a_k&space;=&space;\sum_{1<=k&plus;1<=n}a_{k&plus;1}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sum_{1<=k<=n}a_k&space;=&space;\sum_{1<=k&plus;1<=n}a_{k&plus;1}" title="\large \sum_{1<=k<=n}a_k = \sum_{1<=k+1<=n}a_{k+1}" /></a>.
    - **Delimited Form:** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sum_{k=1}^{n}a_k&space;=&space;\sum_{k=0}^{n-1}a_{k&plus;1}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sum_{k=1}^{n}a_k&space;=&space;\sum_{k=0}^{n-1}a_{k&plus;1}" title="\large \sum_{k=1}^{n}a_k = \sum_{k=0}^{n-1}a_{k+1}" /></a>.

#### Sigma Notation Explained
<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\sum_{P(k)}a_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\sum_{P(k)}a_k" title="\large \sum_{P(k)}a_k" /></a>
 - Formally, we write this as an abbreviation for the sum of all terms <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;a_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;a_k" title="\large a_k" /></a> such that k is an **integer** satisfying a **given property P(k)**.
 - **Property P(k):** is any statement about k that can be either true or false.
 - If P(k) is false for all integers k, we have an `empty sum`.
 - The value of an `empty sum` is defined to be zero.\
&nbsp;
 -  Kenneth E. Iverson introduced a wonderful idea in his programming language **APL**.
 - The idea is simply to enclose a true-or-false statement in brackets, and to say that the result is 1 if the statement is true, 0 if the statement is false.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/RiwaMJv88Mq7UsU3SzC1NNW3spr61xPT2wUdgpbK8ZNXoGJ0vS2viNcDvhlXOs7NxtEdYBdSzsLq)

 - We can rewrite the previous um in the form \
 &nbsp;
 <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\sum_{k}a_k\lceil&space;P(k)\rfloor" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\sum_{k}a_k\lceil&space;P(k)\rfloor" title="\large \sum_{k}a_k\lceil P(k)\rfloor" /></a>
 - If P(k) is false, the term <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;a_k\lceil&space;P(k)\rfloor" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;a_k\lceil&space;P(k)\rfloor" title="\large a_k\lceil P(k)\rfloor" /></a> is 0, so we can safely include it amon the terms being summed.

## 2.2 SUMS AND RECURRENCES
<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;S_n&space;=&space;\sum_{k=0}^{n}a_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;S_n&space;=&space;\sum_{k=0}^{n}a_k" title="\large S_n = \sum_{k=0}^{n}a_k" /></a>\
is equivalent to the recurrence\
&nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;S_0&space;=&space;a_0;" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;S_0&space;=&space;a_0;" title="\large S_0 = a_0;" /></a>\
<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;S_n&space;=&space;S_{n-1}&space;&plus;&space;a_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;S_n&space;=&space;S_{n-1}&space;&plus;&space;a_n" title="\large S_n = S_{n-1} + a_n" /></a>;\
for n>0 or n>=1
 - For example, if <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;a_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;a_n" title="\large a_n" /></a> is equal to a constant plus a multiple of n, the sum-recurrence takes the following general form:\
 &nbsp;
 <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;R_0&space;=&space;\alpha" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;R_0&space;=&space;\alpha" title="\large R_0 = \alpha" /></a>;\
 <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;R_n&space;=&space;R_{n-1}&space;&plus;&space;\beta&space;&plus;&space;\gamma&space;n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;R_n&space;=&space;R_{n-1}&space;&plus;&space;\beta&space;&plus;&space;\gamma&space;n" title="\large R_n = R_{n-1} + \beta + \gamma n" /></a>;\
 for n>0 or n>=1.

## Manipulation of sums
 - Let K be any finite set of integers. Sums over the elements of K can be transformed by using three simple rule:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/7uCLxGDdF4lrcl09OaA8hKeEFWDZYxaUvrMf_7Vn2Fh2ucSlQgEYmr2sX7AhdQV7_zeUzDSidTaH)

1. **Distributive law:** allows us to move constants in and out of a <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\Sigma" title="\large \Sigma" /></a>.
2. **Associative law:** allows us to break a <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\Sigma" title="\large \Sigma" /></a> into two parts, or to combine two <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\Sigma" title="\large \Sigma" /></a>'s into one.
3. **Commutative law:** says that we can order the terms in any way that we please; here p(k) is any permutation of the set of all integers.

#### Example
 - If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;K&space;=&space;\{-1,0,1\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;K&space;=&space;\{-1,0,1\}" title="\large K = \{-1,0,1\}" /></a> and if p(k) = -k -->
    - **Distributive law:** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;ca_{-1}&space;&plus;&space;ca_{0}&space;&plus;&space;ca_{1}&space;=&space;c(a_{-1}&space;&plus;&space;a_0&space;&plus;&space;a_1)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;ca_{-1}&space;&plus;&space;ca_{0}&space;&plus;&space;ca_{1}&space;=&space;c(a_{-1}&space;&plus;&space;a_0&space;&plus;&space;a_1)" title="\large ca_{-1} + ca_{0} + ca_{1} = c(a_{-1} + a_0 + a_1)" /></a>.
    - **Associative law:** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(a_{-1}&space;&plus;&space;b_{-1})&space;&plus;&space;(a_{0}&space;&plus;&space;b_{0})&plus;&space;(a_{1}&space;&plus;&space;b_{1})&space;=&space;(a_{-1}&space;&plus;&space;a_0&space;&plus;&space;a_1)&space;&plus;&space;(b_{-1}&space;&plus;&space;b_0&space;&plus;&space;b_1)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(a_{-1}&space;&plus;&space;b_{-1})&space;&plus;&space;(a_{0}&space;&plus;&space;b_{0})&plus;&space;(a_{1}&space;&plus;&space;b_{1})&space;=&space;(a_{-1}&space;&plus;&space;a_0&space;&p.lus;&space;a_1)&space;&plus;&space;(b_{-1}&space;&plus;&space;b_0&space;&plus;&space;b_1)" title="\large (a_{-1} + b_{-1}) + (a_{0} + b_{0})+ (a_{1} + b_{1}) = (a_{-1} + a_0 + a_1) + (b_{-1} + b_0 + b_1)" /></a>.
    - **Commutative law:** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;a_{-1}&space;&plus;&space;a_0&space;&plus;&space;a_1&space;=&space;a_1&space;&plus;&space;a_0&space;&plus;&space;a_{-1}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;a_{-1}&space;&plus;&space;a_0&space;&plus;&space;a_1&space;=&space;a_1&space;&plus;&space;a_0&space;&plus;&space;a_{-1}" title="\large a_{-1} + a_0 + a_1 = a_1 + a_0 + a_{-1}" /></a>.\
&nbsp;
 - **`Gauss's trick`** can be viewed as an application of these three basic laws.
 - Suppose that we want to compute the general sum of an ***arithmetic progression***.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;=&space;\sum_{0<=k<=n}(a&plus;bk)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;=&space;\sum_{0<=k<=n}(a&plus;bk)" title="\large S = \sum_{0<=k<=n}(a+bk)" /></a>.\
&nbsp;
 - By the commutative law, we can replace k by n-k, obtaining\
&nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;=&space;\sum_{0<=n-k<=n}(a&plus;b(n-k))&space;=&space;\sum_{0<=k<=n}(a&plus;bn-bk)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;=&space;\sum_{0<=n-k<=n}(a&plus;b(n-k))&space;=&space;\sum_{0<=k<=n}(a&plus;bn-bk)" title="\large S = \sum_{0<=n-k<=n}(a+b(n-k)) = \sum_{0<=k<=n}(a+bn-bk)" /></a>\
&nbsp;
  - By using the **associative law**, these two equations can be added using the associative law:\
&nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2S&space;=&space;\sum_{0<=k<=n}((a&plus;bk)&plus;(a&plus;bn-bk))&space;=&space;\sum_{0<=k<=n}(2a&space;&plus;bn)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2S&space;=&space;\sum_{0<=k<=n}((a&plus;bk)&plus;(a&plus;bn-bk))&space;=&space;\sum_{0<=k<=n}(2a&space;&plus;bn)" title="\large 2S = \sum_{0<=k<=n}((a+bk)+(a+bn-bk)) = \sum_{0<=k<=n}(2a +bn)" /></a>\
&nbsp;
 - By using the **distributive law**, since a, b and n are all constants, they can moved outside the summation and then evaluate a trivial sum:\
&nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2S&space;=&space;(2a&plus;bn)\sum_{0<=k<=n}1&space;=&space;(2a&plus;bn)(n&plus;1)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2S&space;=&space;(2a&plus;bn)\sum_{0<=k<=n}1&space;=&space;(2a&plus;bn)(n&plus;1)" title="\large 2S = (2a+bn)\sum_{0<=k<=n}1 = (2a+bn)(n+1)" /></a>.
 - Dividing by 2, we get --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;=&space;\sum_{0<=k<=n}(a&plus;bk)&space;=&space;(a&plus;\frac{1}{2}bn)(n&plus;1)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;=&space;\sum_{0<=k<=n}(a&plus;bk)&space;=&space;(a&plus;\frac{1}{2}bn)(n&plus;1)" title="\large S = \sum_{0<=k<=n}(a+bk) = (a+\frac{1}{2}bn)(n+1)" /></a>.
 - It is important to bear in mind that the function p(k) in the general commutative form is supposed to be a **permutation of all integers**.
    -  In other words, for every integer *n* there should be exactly one integer *k* such that p(k) = n.
    - Transformation like p(k) = c + k or p(k) = c - k, where c is an **integer** constant, are always permutations, so they always work.\
  &nbsp;
#### Perturbation 
 - The process of splitting off a term is the basis of a **perturbation** method that often allows us to evaluate a sum in `closed form`.\
&nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sum_{0<=k<=n}a_k&space;=&space;a_0&space;&plus;&space;\sum_{1<=k<=n}a_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sum_{0<=k<=n}a_k&space;=&space;a_0&space;&plus;&space;\sum_{1<=k<=n}a_k" title="\large \sum_{0<=k<=n}a_k = a_0 + \sum_{1<=k<=n}a_k" /></a>\
&nbsp;
 - The idea is to start with an unknown sum and call it <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S_n" title="\large S_n" /></a>. (Name and conquer):\
 &nbsp;
 <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;S_n&space;=&space;\sum_{0<=k<=n}a_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;S_n&space;=&space;\sum_{0<=k<=n}a_k" title="\large S_n = \sum_{0<=k<=n}a_k" /></a>\
 &nbsp;
  - And then calculate <a href="https://www.codecogs.com/eqnedit.php?latex=S_{n&plus;1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?S_{n&plus;1}" title="S_{n+1}" /></a>:\
 &nbsp;
 <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;S_{n&plus;1}&space;=&space;S_{n}&space;&plus;&space;a_{n&plus;1}&space;=&space;\sum_{0<=k<=n&plus;1}a_k&space;=&space;a_0&space;&plus;&space;\sum_{1<=k<=n&plus;1}a_k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;S_{n&plus;1}&space;=&space;S_{n}&space;&plus;&space;a_{n&plus;1}&space;=&space;\sum_{0<=k<=n&plus;1}a_k&space;=&space;a_0&space;&plus;&space;\sum_{1<=k<=n&plus;1}a_k" title="\large S_{n+1} = S_{n} + a_{n+1} = \sum_{0<=k<=n+1}a_k = a_0 + \sum_{1<=k<=n+1}a_k" /></a>\
 &nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=S_{n&plus;1}&space;=&space;a_0&space;&plus;&space;\sum_{1<=k&plus;1<=n&plus;1}a_{k&plus;1}&space;=&space;a_0&space;&plus;&space;\sum_{0<=k<=n}a_{k&plus;1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?S_{n&plus;1}&space;=&space;a_0&space;&plus;&space;\sum_{1<=k&plus;1<=n&plus;1}a_{k&plus;1}&space;=&space;a_0&space;&plus;&space;\sum_{0<=k<=n}a_{k&plus;1}" title="S_{n+1} = a_0 + \sum_{1<=k+1<=n+1}a_{k+1} = a_0 + \sum_{0<=k<=n}a_{k+1}" /></a>

 - Now, we can work on this sum and try to express it in terms of <a href="https://www.codecogs.com/eqnedit.php?latex=S_n" target="_blank"><img src="https://latex.codecogs.com/gif.latex?S_n" title="S_n" /></a>. If we succeed, we obtain an equation whose ***solution*** is the sum we seek.

#### Another Example (Geometric Progression Sum)
<a href="https://www.codecogs.com/eqnedit.php?latex=S_n&space;=&space;\sum_{0<=k<=n}ax^k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?S_n&space;=&space;\sum_{0<=k<=n}ax^k" title="S_n = \sum_{0<=k<=n}ax^k" /></a>\
&nbsp;
 - The general perturbation scheme previously concluded shows that:\
&nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=S_n&space;&plus;&space;ax^{n&plus;1}&space;=&space;ax^0&space;&plus;&space;\sum_{0<=k<=n}ax^{k&plus;1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?S_n&space;&plus;&space;ax^{n&plus;1}&space;=&space;ax^0&space;&plus;&space;\sum_{0<=k<=n}ax^{k&plus;1}" title="S_n + ax^{n+1} = ax^0 + \sum_{0<=k<=n}ax^{k+1}" /></a>
 - Since x is a constant, the sum on the right is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;xS_n&space;=&space;x\sum_{0<=k<=n}ax^k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;xS_n&space;=&space;x\sum_{0<=k<=n}ax^k" title="xS_n = x\sum_{0<=k<=n}ax^k" /></a> by the `distributive law`.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/toOjtji42ysjQE1MSzgZtpHycrZY13KD3hLlx3u4SkQ5cSUELNP-Zqj-gU-DrQnHm3yEFyrFgJgt)


