# Theory Of Computation - Chapter 1
## Regular Languages
### FINITE AUTOMATA
> Finite automata are good models for computers with an `extremely limited amount of memory`.
#### 1. Real Life Example:
- The controller for an automatic door is an example of an electromechanical device that employs finite automata computational model.
- The controller is in either of `two states`: "OPEN" or "CLOSED".
- There are `four input conditions`: "FRONT", "REAR", "BOTH" and "NEITHER".\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/mq_6Zqiz2fHa_Q-8Sfqzvrc_NgpxtcGjvk5ICJx5ZRFtZHHpy3MAF6aHMYXzOj3ratzVeXjDRtvN)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/mwmNoKuR0Y0WdLObVgQ1LB2h67jCFLgSAATjSHCQEJBpAQN_CNgPcwXWLCDKri1STpppIeSV3Du5)

#### 2. Abstract Definition
![enter image description here](https://lh3.googleusercontent.com/8PUnPkZ1PD3VoR8kXt7nzdT9VX5xm9_RxWEQqfrOLqeL9jlWe3LatjLi-_bdRrLP3pNp1thtR8Ga)

 - **State Diagram** --> the name of the diagram of the finite automaton M1.
 -   **States** --> this example has three states; q1, q2 and q3.
 - **Accept States** --> has a double circle. In this example; q2.
 - **Start State** --> has an arrow pointing to it. In this example; q1.
 - **Transitions** --> the arrows going from one state to another.
 - When this automaton receives an input string, it `processes that string` and `produces an output` which is either **accept** if it ends at an accept state or **reject** if it doesn't end at an accept state.

#### 3. Formal Definition of a Finite Automaton
![enter image description here](https://lh3.googleusercontent.com/sMSfp1E604Ekqx-arUeR0dAL4dxLR_KdLQQPzgvPjHBXLaiU0Cqt53RWkLgewQ5EVqOtpJGUY1Ev)
 - The formal description allows for the set of accept states to have no states because F can be an empty set which is also a subset of Q.
 - The transition function specifies exactly one next state for each possible combination of a state and an input symbol.
 - If A is set of all the strings that the machine M accepts -->
    - We say that ***A is the language of machine M***, and write L(M) = A.
    - We say that ***Machine M recognizes/ accepts the language A***. 
- A machine may accept several strings, but it always recognizes one language.
- If A is an empty set, we say that the machine recognizes the empty language.
- If the start state is also an accept state, then the machine accepts the empty string.
#### 4. Examples
![enter image description here](https://lh3.googleusercontent.com/HX00-3_aae9DkYtzI2YVsYfH8-CGvqwyMH4AT6MuYePUVEXg1a9ItgnLOedBwMdKwPOKyyQdeaPO)\
&nbsp;
 - M1 accepts all strings that have at least one 1 and an even number of 0 follow the 1.

![enter image description here](https://lh3.googleusercontent.com/aHMrQ4WassQOIqF8pMs3FD_H2OZAdTvkejmVmHML09ZNsSnp3_3Uf_dNshuk-ejLXf7jv-MiCozL)

- M2 accepts all strings that end with 1.

![enter image description here](https://lh3.googleusercontent.com/_XcAcOiE-mwXkpBzcevsK1cYh9lqwu8BnApcU4T_jHUopUCJ6G6Bn7ahfy4I0GZ9N1WYKonj0KQp)

- M3 accepts all strings that end with 0, or the empty string.

![enter image description here](https://lh3.googleusercontent.com/0CQEv1eRQFXXrb7tEHlTWvCkPPbbL0uyX2opURmC5atmTF5gyuhsde-KqvP6E0PJ7w9cu61mEEz2)\
&nbsp;
 - M4 accepts all strings that end with the same symbol as the starting symbol.
 
![enter image description here](https://lh3.googleusercontent.com/iIHaUW9EZzcYsHVXpLWJwU5ncSJDeYCV231zWPY9EberKdpx0ivrNB6Tl9H3HfSXLk6AEId9o28n)

- M5 keeps a running count of the values in the string. If it reads a RESET, it resets the count to 0. It accepts sums that are divisible by 3.
  - For each i>=1, there exists a language <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{i}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{i}" title="\large A_{i}" /></a> which is the set of all strings with count that is divisible by i.
  - For this language there is a machine <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;B_{i}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;B_{i}" title="\large B_{i}" /></a> that recognizes it.
  - This machine is a sequence of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(Q_{i},\Sigma,&space;\delta_{i},q0,\{q0\})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(Q_{i},\Sigma,&space;\delta_{i},q0,\{q0\})" title="\large (Q_{i},\Sigma, \delta_{i},q0,\{q0\})" /></a>.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;Q_{i}&space;=&space;\{q0,q1,..q_{i-1}\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;Q_{i}&space;=&space;\{q0,q1,..q_{i-1}\}" title="\large Q_{i} = \{q0,q1,..q_{i-1}\}" /></a> has i elements.

![enter image description here](https://lh3.googleusercontent.com/be6c-WKWB_lSpGsv0iBXyXBcMRF9VD5zETVix5tBhiVXN_B9_forA5cgu0OBuRxnYyZLxYPYzRyt)
#### 5. Formal Definition of Computation
 - Let w = w1w2w3..wn where each wi is a member of the alphabet.
 - The M **accepts** w if a sequence of states r0, r1, r2, ...rn. in Q exists with three conditions:
![enter image description here](https://lh3.googleusercontent.com/bK_26Ofx4fNr9i0UjzRAjSmEYkK8VgPy37HwC7k9RZvKXblvgmNk_MoDchMJVQaj-p8nocCGpR0W)

> A language is called a ***regular language*** if some finite automaton recognizes it.

### THE REGULAR OPERATORS
![enter image description here](https://lh3.googleusercontent.com/rqZ91_TOQLjwdwVmyDN3jaeW7pHBm3HZPNd8STFWGDrYmMEHUsp0YB5ouxbKR5eynIRD8D-qvt_3)\
&nbsp;
 - Union takes the strings in A and strings in B and lumps them together in one language.
 - The concatenation is like cartesian product. It concatenates each string in A with all the strings in B.
 - Star takes any number of strings in A and concatenates them together. It is an **unary operator**. Because any number includes 0, A* always includes the empty string.

![enter image description here](https://lh3.googleusercontent.com/F1AJuvEEkjkmWRo7oF2_s08mrsoLUuhn8JWvsjhiBX2D4f9mgNjVaU3OTW9K8pE_WLIB2Zf6bmyk)\
&nbsp;
### CLOSURE OF REGULAR LANGUAGES
 - Generally speaking, a `collection` of `objects` is `closed` under some `operation`, if applying the operation to members of the collection returns an object still in the collection.
 
 #### PROOF 1 (UNION) -- proof by construction
  - The class of regular languages is closed under the union operator.
  - In other words, if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_1" title="\large A_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_2" title="\large A_2" /></a> are regular languages, so is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_1&space;\cup&space;A_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_1&space;\cup&space;A_2" title="\large A_1 \cup A_2" /></a>.\
&nbsp;
 -   Because <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_1" title="\large A_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_2" title="\large A_2" /></a> are regular languages, each one is recognized with a state machine <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_2" title="\large M_2" /></a>.
 - The union of them has to have a state machine <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M" title="\large M" /></a> that accepts them.
 - It can be made by simulating both <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_2" title="\large M_2" /></a> simultaneously.
 - Machine M must accept the input exactly when either M1 or M2 accepts it.
 - Since simultaneous simulations cannot be done in parallel, and the tape cannot be rewinded, we can keep track by making a tuple of both current states for the M1 and M2.
 - If M1 has k1 states and M2 has k2 states, the number of pairs of states is k1 X k2.
 - The accept states are those pairs wherein either M1 or M2 is an accept states.

![enter image description here](https://lh3.googleusercontent.com/yCzVwZa0GHLL69buHGDkQp0EQ_EV3q2gnF7G0lCBpFF8xFGDcZvIp-Gf7F1tFrsv-KAqiAVu-kl0)

### NONDETERMINISM
> Nondeterminisim is a generalization of determinism, so every `deterministic finite automaton` is automatically an `nondeterministic finite automaton`.

- **Rules:**
1. *`Zero or more arrows`* may exit *`from each state`* for *`each symbol`* in the alphabet.
2. *`Zero or many arrows`* may exit *`from each state`* with the *`label epsilon`* <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\epsilon" title="\large \epsilon" /></a>.

- **Computation:**
1. After `reading the symbol`, the `machine splits` into `multiple copies` of itself and *follows* all the possibilities in parallel.
4. If there are subsequent choices, the machine `splits again`.
5. If the `next input symbol doesn't appear` on any of the arrows exiting the state occupied by a copy of the machine, that `copy of machine dies`, along with the branch of the computation associated with it.
6. If `any of the copies` of the machine is in an accept state at the end of the input, the `NFA accepts` the input string.
7. If a state with an epsilon symbol on an exiting row is encountered, without reading the input, the machine splits into multiple copies, one following each of the exiting epsilon-labeled arrows and one staying at the current state. Then the machine proceeds nondeterministically as before.

![enter image description here](https://lh3.googleusercontent.com/r9MDfNje3jLH3ZveqcuvSAPyXDhELd-OSG5gyYioyoLQk9f6WRuxsSV6_TftA1bn36RTXD0J4Ayx)
***
1. **Example:**
- NFA:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/aI2Umx1Esk7qhOy7DSYAGkk1eZXwwXw3_9Dm42SPNflrhGK43fGmaRh_pTCorrhJmuf63zeHi94n)\
&nbsp;
- Walkthrough:010110\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/BJdr8Jlvo2ehztvp3fhfisybGTT01X44o7Ymjl1RSQuFcfE_Lp0uLukOqLZp673o6zcmR3zIJQ2e)
- Language: all strings that have substrings 101 or 11.

2. **Example:**
- NFA:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/1sR4Zyg9UQ1cm8GLnEQXtZYABIj1yxKYgj8D868n56CPOcRn4n34v2AOvRl-_EUZ1zJqwjQWgfH7)\
&nbsp;
- Walkthrough:000100\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/bD-30-7W6sSJMtSuQnXyYePkiAeAzxiXxsffd3pbFCnvIm9yGDI8XIhfT238b7s4Nbey6a0_8hko)
- Language: accepts all strings that have a 1 in the third position from the end.

3- NFA:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/n456lCdyQZRNGDs7yWCgto3TtyKTuHu5EfMjARqz7QgKySko43l-NT1ZwRLnyxTlvErsh81ybMu5)\
&nbsp;
 - Language: all strings that have 0^k where the subscript k represents the number of consecutive zeros in the string and where k is a multiple of 2 or 3.
 - Methodology: It first starts to guess that it k is a multiple of 2 or k is a multiple of 3 and then tests out if this is true. Before starting to read the first input, it goes to an accept state because the language accepts the empty string.

#### Formal Definition of a Nondeterministic Finite Automaton
![enter image description here](https://lh3.googleusercontent.com/OUpHzZrKiyI5T4TF57K86i31u1E34WXuGzT2Q1PAjf6aZzbIJtrzAPL_g1twSMvsMA3yc9vQ8HlH)\
&nbsp;
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma_{\epsilon}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\Sigma_{\epsilon}" title="\large \Sigma_{\epsilon}" /></a> is the regular alphabet union the empty string.
 - P(Q) is the power set of the set Q.
- Example:

![enter image description here](https://lh3.googleusercontent.com/SZBwuFE2dSgPl1OQMknMlApTCbMoBDbV2FpIvhGAZh5vYQUCyMCMJ8_HTuc6SQpcmxYUllkaEXWh)\
&nbsp;
 - We can say that **N** accepts the string w if we can divide it so that it w=y1y2..ym, where each yi is a member of the new version of the alphabet set that includes the epsilon.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/yIL-F_Og1-OKBezObzegXNHlmXOlqIv6T6OBmkAgDaMN0_0eDqpHrB_6f0fgSFGXiq8NvLwmGsFa)

****
#### PROOF: every nondeterministic finite automaton has an equivalent deterministic finite automaton
 - Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N&space;=&space;\{Q,\Sigma,\delta,q0,F\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N&space;=&space;\{Q,\Sigma,\delta,q0,F\}" title="\large N = \{Q,\Sigma,\delta,q0,F\}" /></a> be an NFA that recongizes some language A.
 - We construct the DFA <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M&space;=&space;\{Q',\Sigma,\delta',q0',F'\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M&space;=&space;\{Q',\Sigma,\delta',q0',F'\}" title="\large M = \{Q',\Sigma,\delta',q0',F'\}" /></a> that recognizes the same language A.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/O0jlqpIg31k6ddLS3mDXarVgZvp0qMAcJpdCMG8TAnX8h2kiy6MBaiPEkpJo5uvJREhZtFrdUvTX)\
&nbsp;
 - For any state *R* of *M* we define *E(R)* to be the collection of states that can be reached from R by going only along <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\epsilon" title="\large \epsilon" /></a> arrows, including the members of R themselves.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/uz1XezAgYy_R2wBUi54JDKecoPEnxNaa6Y_bhVMePYmLBDBYHyUtpuIIIVo9zpmtoxiTpScvh4qg)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/K5IjZ_9OQGfnBMEuMy_G4N8pBrLXEQFfeWKjx_vhPJ10Xgvj2x_qnoNf1i18NKid9iJJDwW2lzEL)\
&nbsp;
 - NFA:

![enter image description here](https://lh3.googleusercontent.com/5go_OGT8yZ6a-VDmoba8i5i3whZQ3xYE9SeNknqR5BODJ3alQdqzu9uvDOC608f_ZG3vGvd-vHw9)\
&nbsp;
 - DFA:

![enter image description here](https://lh3.googleusercontent.com/NDThO357gR5QSjC8abWULZ_uIX__4At0Fldh_jsOnNaLjv8pSQTwOdPH4-MJsA3dgL4sibfiOA76)\
&nbsp;
 - We may simplify this machine by observing that no arrows point at states {1} and {1,2}, so they may be removed without affecting the performance of the machine.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/4TszTWZqpzqI4EBwPDXJbTNJNKkgWC44P4ixDXeKfvHkZLi5ZUhwLVJVlHeo0vDdceEPDlZzZdIV)
\
&nbsp;
#### PROOF: the class of regular languages is closed under the union operation.
 - We have regular languages `A1` and `A2` and want to prove that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A1&space;\cup&space;A2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A1&space;\cup&space;A2" title="\large A1 \cup A2" /></a> is regular.
 - This idea is to take two NFAs, `N1` and `N2` for `A1` and `A2`, and combine them together into one new NFA.
 - Machine N must accept its input if either N1 or N2 accepts this input.
 - The new machine has a `new start state` that branches to the start states of the old machine with <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\epsilon" title="\large \epsilon" /></a> arrows.
 - In this way, the machine `nondeterministically` guesses which of the two machines accepts the input.\
&nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/uU19gQSjlWOFlrekuQwMVrABQ1oHmCGQ6EbHTxUBrzfdF973-j_Do95BSv-HWRkYE6iMocAPHKTF)\
 &nbsp;
 ##### PROOF
 - Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N_{1}&space;=&space;\{Q_{1},\Sigma,\delta_{1},q_{1},F_{1}\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N_{1}&space;=&space;\{Q_{1},\Sigma,\delta_{1},q_{1},F_{1}\}" title="\large N_{1} = \{Q_{1},\Sigma,\delta_{1},q_{1},F_{1}\}" /></a>.
 - Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N_{2}&space;=&space;\{Q_{2},\Sigma,\delta_{2},q_{2},F_{2}\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N_{2}&space;=&space;\{Q_{2},\Sigma,\delta_{2},q_{2},F_{2}\}" title="\large N_{2} = \{Q_{2},\Sigma,\delta_{2},q_{2},F_{2}\}" /></a>.
 - Construct <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N&space;=&space;\{Q,\Sigma,\delta,q_{0},F\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N&space;=&space;\{Q,\Sigma,\delta,q_{0},F\}" title="\large N = \{Q,\Sigma,\delta,q_{0},F\}" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/XF0OA3zzSrcASRQzlgq3hPxaVAt9Lpo4ftwRmJrh-IYjJvbY49dpB0_NhibxCpxKaZEPrBuJeSC_)\
&nbsp;
#### PROOF: the class of regular languages is closed under the concatenation operation.
 - We have regular languages `A1` and `A2`, and we want to prove that A1 . A2 is regular.
 - The idea is to take two NFAs, N1 and N2 for A1 and A2, and combine together into a new NFA N as we did for the case of the union.
 - Assign `N's start state` to be the `start state for N1`.
 - The accept states of N1 have additional <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\epsilon" title="\large \epsilon" /></a> arrows that nondeterministically allow branching to N2 whenever N1 is in an accept state, signifying that is has found an initial piece of the input that constitutes a string in A1.
 - The accept states of N are the accept states of N2.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/1D_9dkWfsfK9jT3TcGHQdDP_9-hIrHRq_ajo23ZgNM7orKpvY6PQjq8CG83mZlJm_Sn4kx-e-qn8)\
&nbsp;
##### PROOF
 - Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N1&space;=&space;\{Q_{1},\Sigma,\delta_{1},q_{1},F1\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N1&space;=&space;\{Q_{1},\Sigma,\delta_{1},q_{1},F1\}" title="\large N1 = \{Q_{1},\Sigma,\delta_{1},q_{1},F1\}" /></a>.
 - Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N2&space;=&space;\{Q_{2},\Sigma,\delta_{2},q_{2},F2\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N2&space;=&space;\{Q_{2},\Sigma,\delta_{2},q_{2},F2\}" title="\large N2 = \{Q_{2},\Sigma,\delta_{2},q_{2},F2\}" /></a>.
 - Construct <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N&space;=&space;\{Q,\Sigma,\delta,q_{0},F\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N&space;=&space;\{Q,\Sigma,\delta,q_{0},F\}" title="\large N = \{Q,\Sigma,\delta,q_{0},F\}" /></a>.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/XoQFv322FrLdZ4WR7CMfSh-ln1M3pJVe_RLDhZ_H7fdkYNoNx9n5u1eFQt95UM5I0kgklQvITMrm)\
 &nbsp;
 #### PROOF: the class of regular languages is closed under the star operation.
  - We have a regular language A1 and we want to prove that A1* is also regular.
  - We take an NFA N1 for A1 and modify it to recognize A1*.
  - The resulting NFA N will accept its input whenever it `can be broken into several pieces` and N1 accepts each piece.
  - We can construct N like N1 with additional <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\epsilon" title="\large \epsilon" /></a> arrows  returning to the start state from the accept states.
  - This way, when processing gets to the end of a piece that N1 accepts, the machine has the option of jumping back to the start state.
  - We add a `(1) new start state` which is also an `(2) accept state` and which has an <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\epsilon" title="\large \epsilon" /></a> `(3) arrow` to the old start state.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/6JP-S_b-fYDfyz_5rbJpPFxq_kuHRvdWxDMvCMk97UX7pGLH0hSJP2EU4FRpNXiY1tXvcZSPir1q)

##### PROOF
 - Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N1&space;=&space;\{Q_{1},\Sigma,\delta_{1},q_{1},F1\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N1&space;=&space;\{Q_{1},\Sigma,\delta_{1},q_{1},F1\}" title="\large N1 = \{Q_{1},\Sigma,\delta_{1},q_{1},F1\}" /></a>.
- Construct <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N&space;=&space;\{Q,\Sigma,\delta,q_{0},F\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N&space;=&space;\{Q,\Sigma,\delta,q_{0},F\}" title="\large N = \{Q,\Sigma,\delta,q_{0},F\}" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/vUHKVf1erL-QNChJyPrWYkuc5hRZbGzUHMZ03cY1jQFUr0ktS5nLzJezrh56rXKsjeeR3Js0oQvN)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/j67hOHFtFIoQ5RaoNjtfwdZ3EXgLBWux5r19djp6S9rcYd3aMsTn0ihSqvnfGxw_sRgZkcrnVxr7)

# Regular Expressions
> The `value` of a `regular expression` is a **language**.

> 1. Regular expressions have an important role in computer science applications.

>  - In applications involving text, users may want to search for strings that satisfy certain patterns. Regular expressions provide a powerful tool for describing such patterns.

>  - `Utilities` such as `AWK` and `GREP` in `UNIX`, modern `programming languages` such as `PERL`, and `text editors` provide mechanisms for the description of patterns using regular expressions.

> 2. Regular expressions are useful tools in the design of compilers for programming languages.

>  - Elemental objects in in programming languages, called **tokens**, such as the `variable names` and `constants`, may be described with regular expressions.

>  -  A numerical constant that may include a fractional part and/ or sign may be described as a member of the language

![enter image description here](https://lh3.googleusercontent.com/RXGDKknfdrps549iGsyzmYwCnEYgkbCuLYjLhx-7mCA23dS4oEJ4EbYqzjHMKrLcYv02dVQsagnn)\
&nbsp;
 - Where D = {0,1,2,3,4,5,6,7,8,9} is the alphabet of decimal digits.
 - Examples of generated strings are: `72`, `3.14159`, `+7.`, `-.01`.
> When we want to distinguish between a regular expression R and the language it describes, we write L(R) to be the language of R.

#### Examples
 - In this case the value is the language consisting of all strings starting with 0 or 1 followed by any number of 0s.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/pZzJQpH05H6kHM0qCkaIvkZ940oN7ddid9R3DooypY35_ci1TV8t8C4RsWKHpUh0M9VU19xdhb86)\
&nbsp;
 - The symbols `0` or `1` are shorthand for the sets `{0}` and `{1}`.
 - Thus, the value of this part is the language <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{0\}&space;\cup&space;\{1\}&space;=&space;\{0,1\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{0\}&space;\cup&space;\{1\}&space;=&space;\{0,1\}" title="\large \{0\} \cup \{1\} = \{0,1\}" /></a>
 - The symbol `0*`  is a shorthand for the set `{0}*`.
 - Thus the value of this part is the language consisting of all strings containing any number of 0s.\
 &nbsp;
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\Sigma" title="\large \Sigma" /></a> describes the language consisting of all strings of length 1.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma^{*}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\Sigma^{*}" title="\large \Sigma^{*}" /></a> describes the language consisting of all strings over an alphabet.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma^{*}1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\Sigma^{*}1" title="\large \Sigma^{*}1" /></a> describes the language consisting of all strings that end with 1.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(0\Sigma^{*}1)&space;\cup&space;(\Sigma^{*}1)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(0\Sigma^{*}1)&space;\cup&space;(\Sigma^{*}1)" title="\large (0\Sigma^{*}1) \cup (\Sigma^{*}1)" /></a> describes the language consisting of all strings that either start with 0 and 1 or end with 1.\
&nbsp;
#### Precedence
 - In regular expressions, the **star** operation is performed first, followed by **concatenation**, and finally **union**, unless parentheses are used to used to change the usual order.

#### Shorthands
 - For convenience, we let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R^{&plus;}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R^{&plus;}" title="\large R^{+}" /></a> be shorthand for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;RR^{*}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;RR^{*}" title="\large RR^{*}" /></a>.
 - Thus, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R^{&plus;}&space;\cup&space;\epsilon&space;=&space;R^{*}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R^{&plus;}&space;\cup&space;\epsilon&space;=&space;R^{*}" title="\large R^{+} \cup \epsilon = R^{*}" /></a>.
 - In addition, we use let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R^{k}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R^{k}" title="\large R^{k}" /></a> be shorthand for k Rs concatenated together.


### FORMAL DEFINITIONS OF REGULAR LANGUAGES
![enter image description here](https://lh3.googleusercontent.com/dYVIJpo8uoJxpjDkUGe34mls8aozGto1YhChIb9yL4reZT_rD5CZnNEu-kyM8wgFGHj5H0L5_0uT)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/be1FxXYpjMgh6QhN8uekGdXeVdzWgS7bW-1_-OF9EQSA9dVaUrMLzY19zITAM2g_Ic_N2RXzs5pW)

### EQUIVALENCE WITH FINITE AUTOMATA
#### Lemma 1: If a language is described by a a regular expression, then it is regular.
##### PROOF IDEA: 
 - Say that we have a regular expression R describing some language A. We show how to convert R into an NFA recognizing A. By corollary 1.40, if an NFA recognizes A then A is regular.
##### PROOF:
1. `Case 1`: R  = a -> L( R )  = {a}.

![enter image description here](https://lh3.googleusercontent.com/HdMQybpSjn8u2G6R1r8YhtlMk6kF9HrCCCSN0Oe5N7wbqJhcNKu4nieY0qFEEBm0rGYJ_h-sY1Rb)\
&nbsp;
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N&space;=&space;(\{q1,q2\},\Sigma,&space;\delta,&space;q1,&space;\{q2\})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N&space;=&space;(\{q1,q2\},\Sigma,&space;\delta,&space;q1,&space;\{q2\})" title="\large N = (\{q1,q2\},\Sigma, \delta, q1, \{q2\})" /></a>.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta(q1,a)&space;=&space;{q2}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta(q1,a)&space;=&space;{q2}" title="\large \delta(q1,a) = {q2}" /></a>.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta(r,b)&space;=&space;\emptyset" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta(r,b)&space;=&space;\emptyset" title="\large \delta(r,b) = \emptyset" /></a> for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r&space;\neq&space;q1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r&space;\neq&space;q1" title="\large r \neq q1" /></a> or <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b&space;\neq&space;a" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b&space;\neq&space;a" title="\large b \neq a" /></a>.

2. `Case 2:` <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R&space;=&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R&space;=&space;\epsilon" title="\large R = \epsilon" /></a> -> L( R )  = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{\epsilon\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{\epsilon\}" title="\large \{\epsilon\}" /></a>.

![enter image description here](https://lh3.googleusercontent.com/d0l0zUSEJODc7eTqmqwsFVgVxEP0EpKrhBLsz2ub7U5exYWVENZtq239h9IBA0jNCrHRyMDtyn1M)\
&nbsp;
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N&space;=&space;(\{q1\},&space;\Sigma,&space;\delta,&space;q1,&space;\{q1\})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N&space;=&space;(\{q1\},&space;\Sigma,&space;\delta,&space;q1,&space;\{q1\})" title="\large N = (\{q1\}, \Sigma, \delta, q1, \{q1\})" /></a>.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta(r,b)&space;=&space;\emptyset" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta(r,b)&space;=&space;\emptyset" title="\large \delta(r,b) = \emptyset" /></a> for any r or b.

3. `Case 3:` R = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\emptyset" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\emptyset" title="\large \emptyset" /></a> -> L( R )  = \{\}.

![enter image description here](https://lh3.googleusercontent.com/-1z4DIBC3My8BcliqH7SHxxrGMSvpdI2h_nb1XZK2RlZLW-4xTL5gKRJSPBOels1IIQB6WHCkKYQ)\
&nbsp;
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;N&space;=&space;\{{q1},&space;\Sigma,&space;\delta,&space;q1,&space;\emptyset\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;N&space;=&space;\{{q1},&space;\Sigma,&space;\delta,&space;q1,&space;\emptyset\}" title="\large N = \{{q1}, \Sigma, \delta, q1, \emptyset\}" /></a>.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta(r,b)&space;=&space;\emptyset" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta(r,b)&space;=&space;\emptyset" title="\large \delta(r,b) = \emptyset" /></a> for any r or b.
  - We construct the NFA for R from the NFAs for R1 and R2 (or just R1)and the appropriate closure constructions.
 
 ##### Examples of NFA closure construction
![enter image description here](https://lh3.googleusercontent.com/6k08uTVeJFK367rZtiq_fWzfyOvHKoB8RR_zlmc74eXTFCvG3r8MeLgjRWJQtHlVDBc0ZCqV_M5f)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/1Y_naa34yU0EoYAFLyGSd9FuSaoT3rsUAhpHuGw6cH1RFlBLugQQjD5bmRbDtbarH0dmZTmPOllT)

#### Lemma 2: If a language is regular, then it is described by a regular expression. 
#### PROOF IDEA: 
 - We need to show that, if a language a is regular, a regular expression describes it. Because A is regular, it is accepted by a DFA. We describe a procedure for converting DFAs into equivalent regular expressions.
 - `First`, we show how to convert DFAs -> **GNFAS (Generalized Nondeterministic Finite Automaton)**.
 - `Then`, we show how to convert GNFAs -> regular expressions.

#### Generalized Nondeterminstic Finite Automaton
![enter image description here](https://lh3.googleusercontent.com/W9EoWWeXV2qJdtvy13dReZAd1uW8cixm7zQcXUqQp49S63cslCnpVAQK4bAGwxxvmz0TBOM8rgSJ)\
&nbsp;
 - GNFAs are simply `nondeterminstic finite automata` wherein the `transitions arrows` may have any `regular expressions` as `labels`, instead of only members of the alphabet or <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\epsilon" title="\large \epsilon" /></a>. 
 - Ther GNFA reads `blocks of symbols from the input` not necessarily one symbol at a time as an ordinary NFA.

- **Rules:**
   - The start state has transition arrows **going to every other state** but no arrows coming in from any other state.
   - There is only `one` accept state, and it has arrows **coming in from every other state** but but no arrows going to any other state. Furthermore, the start state is `not the same` as the accept state.
   - Except for the start and accept states, one arrow goes from every state to every other state and also from each state to itself.
 - **Conversion of a DFA to a GNFA:**
   - We add a new start state with an <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\epsilon" title="\large \epsilon" /></a> arrow to the old start state.
   - We add a new accept state with an <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\epsilon" title="\large \epsilon" /></a> arrow from the old accept states.
   - If any arrows have multiple labels, we replace each with a single arrow whose label is the union of the previous labels.
   - Finally, we add arrows labelled <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\empty&space;set" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\empty&space;set" title="\large \empty set" /></a> between states that had no arrows.
 - **Conversion of a GNFA to a regular expression:**
   - Suppose that the GNFA has `k` states.
   - The, because a GNFA must have a start and accept state and they must be different from each other, we know that `k>=2`.
   - If `k>2`, we construct an equivalent GNFA with `k-1 states`.
   - This step can be repeated on the new GNFA untill it is reduced to two states.
   - If `k=2`, the GNFA has a single arrow that goes from the start state to the accept state.
   - The label of this arrow is equivalent to a regular expression.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/bNQa8BT5h2NEhkIIk7WBTZOJNDrqjP_8UjQwbz372kTOfdpxeULpYX6iZFR-eReQMnfIaYcjOeMU)\
  &nbsp;
- **Construction of equivalent GNFAs with fewer states:**
   - We do so by selecting a state, ripping it out of the machine, and repairing the remainder so that the same language is recognized.
   - Any state will do so provided that it is `not the accept or start state`.
   - The new GNFA without the ripped state is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;G&space;=&space;(Q',&space;\Sigma,&space;\delta',&space;q_{startstate},&space;q_{acceptstate})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;G&space;=&space;(Q',&space;\Sigma,&space;\delta',&space;q_{startstate},&space;q_{acceptstate})" title="\large G = (Q', \Sigma, \delta', q_{startstate}, q_{acceptstate})" /></a>.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;Q'&space;=&space;Q&space;-&space;\{q_{rip}\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;Q'&space;=&space;Q&space;-&space;\{q_{rip}\}" title="\large Q' = Q - \{q_{rip}\}" /></a>.
   - For <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_{i}&space;\in&space;Q'-\{q_{acceptstate}\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_{i}&space;\in&space;Q'-\{q_{acceptstate}\}" title="\large q_{i} \in Q'-\{q_{acceptstate}\}" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_{j}&space;\in&space;Q'-\{q_{startstate}\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_{j}&space;\in&space;Q'-\{q_{startstate}\}" title="\large q_{j} \in Q'-\{q_{startstate}\}" /></a> let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta'(q_{i},q_{j})&space;=&space;(R1)(R2)*(R3)\cup(R4)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta'(q_{i},q_{j})&space;=&space;(R1)(R2)*(R3)\cup(R4)" title="\large \delta'(q_{i},q_{j}) = (R1)(R2)*(R3)\cup(R4)" /></a>.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R1&space;=&space;\delta({q_{i},q_{rip}})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R1&space;=&space;\delta({q_{i},q_{rip}})" title="\large R1 = \delta({q_{i},q_{rip}})" /></a>.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R2&space;=&space;\delta({q_{rip},q_{rip}})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R2&space;=&space;\delta({q_{rip},q_{rip}})" title="\large R2 = \delta({q_{rip},q_{rip}})" /></a>.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R3&space;=&space;\delta({q_{rip},q_{j}})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R3&space;=&space;\delta({q_{rip},q_{j}})" title="\large R3 = \delta({q_{rip},q_{j}})" /></a>.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R4&space;=&space;\delta({q_{i},q_{j}})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R4&space;=&space;\delta({q_{i},q_{j}})" title="\large R4 = \delta({q_{i},q_{j}})" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/3wY1-YWSkjisf5N78jFGvNFtF4MStV-OcA2hs5Zou7kwRiL4Owl12kS8lAPtMVAoUEXVlqijkxuW)\
&nbsp;
#### PROOF
 - A GNFA is similar to a nondeterminstic finite automaton except for the transition function, which has the form:\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/7T33oDF31xmBOUgwUw66OaFp68YOKImrq5WELZzKOKstSHkrm6tSLRdH6g8d3tkD-OWvRgGAz2zS)\
 &nbsp;
  - The symbol `R` is the collection of all regular expressions over the alphabet <a href="https://www.codec.ogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\Sigma" title="\large \Sigma" /></a>.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/_slG6hcnyukAChL0-vbFClVnMr2juhbYx5wKUrPICiMZoAfMUDyFY2QHepViuYO-H3R8RdL4wqo1)\
 &nbsp;
  - A GNFA accepts a string w if w=w1w2w3..wk where each wi is in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma^{*}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\Sigma^{*}" title="\large \Sigma^{*}" /></a> and a sequence of q0, q1,...qk exists such that:
    - q0 = q startstate.
    - qk = q accept state.
    - For each i, we have <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_{i}&space;\in&space;L(R_{i})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_{i}&space;\in&space;L(R_{i})" title="\large w_{i} \in L(R_{i})" /></a>, where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R_{i}&space;=&space;\delta(q_{i-1},q_{i})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R_{i}&space;=&space;\delta(q_{i-1},q_{i})" title="\large R_{i} = \delta(q_{i-1},q_{i})" /></a>; in other words, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R_{i}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R_{i}" title="\large R_{i}" /></a>.

#### Examples
 - **Example 1:**\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/gaOtbWoz1IjXKR0r76jdiDQsZozs2sVA9f1r45K3bSl-9QSbcEv70raaUHSPDDgoBFRbiDXNQQ9l)\
&nbsp;
 - **Example 2:**\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/ko2IbD1Et610tbKyIlVMFXXCtsUYJshc_AMHTrTsWES15qEGj4pM6Gd-w4IHOjGxDXeF4Wf2V81j)

## NONREGULAR LANGUAGES
> Let's take the language <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;B&space;=&space;\{0^n1^n&space;|&space;n>=0\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;B&space;=&space;\{0^n1^n&space;|&space;n>=0\}" title="\large B = \{0^n1^n | n>=0\}" /></a>.
 - If we attempt to find a DFA that recognizes B, we discover that the machine seems to need to remember how many 0s have been so far as it reads the input.
 - Because the number of 0s is unlimited, the machine will have to keep track of an unlimited number of possibilities.
 - But it cannot do with any `finite number` of `states`.\
 &nbsp;
  - Just because the language appears to require *`unbounded memory`* doesn't mean that it is necessarily *`nonregular`*.
 
 ### THE PUMPING LEMMA FOR REGULAR LANGUAGES
  - This theorem states that **all regular languages** have a special property:
     - All strings in the language can be "pumped" if they are at least as long as certain special value, called the ***pumping length***.
     - This means that each such string contains a section that can be repeated any number of times with the resulting string `remaining in the language`.

![](https://lh3.googleusercontent.com/tUvoqMLNAk0xPQSVVA47OYjb2IpYMnCUFKujhU8bgB-BjiiMgU1ivcMJSQG0N0iaW-QaxTDs5C6aBtoUu7hsMeAzepieznsDi6JPmTaYuwCZOgY9bmK8ukQ5VosH9KywVzteeWu1adSZ8bYfAeWKAYjOP7Q6UMxLIMAXDm4h4Ppy9BLz2Obg1xtbMB5lGStGv3eSfYQqWh_nPXS5fQjPNeDUTbreVrO9M42YaVM6V_TS6GIeaO2Hhkq5h0Fe8jOyOo05RqaQNIE5gb8GKcX3gfeV920BV6jX-c9L79YyRThp6lJTG4El7FsMGWxkQixHifpftORSThKjIalphem7ZqkRqWJ3a-1tqxHcshdVZE6EI8iI2lHAwf8LoKL_rO2JGIJk-nI0-MfIlwyZnZRZCW1NgKE11v9EjLti-noEEBAR04UbLBXa2OiQsQGt3oP2CkzHMWIPioEEqA9Z4pSf4Pi9udBVAlBj5sEeL2Zkmi07aGestcSoEhB-v7yJYQQ0r-cPGG4-VnXXxPzwpi4C5rQnXLjU3cbGiMpyeC-qHS3VnwqZuDr2_N5btgbF8YKACMJ1HPIm5-lAHBu3It96t5wl5xZ5fz4QACg3QPJtEHVjGS1cPYYhdJEoUKDEYjhsjGjrmkwv11tjdJ274hvTlSu0ZrYiN3eROYNl0BAp586-0wIDmalELg=w665-h164-no)     
\
&nbsp;
 - **Remember:**
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;|s|" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;|s|" title="\large |s|" /></a> is the length of the string.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;s^i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;s^i" title="\large s^i" /></a> string concatenated with itself i times.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;s^0&space;=&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;s^0&space;=&space;\epsilon" title="\large s^0 = \epsilon" /></a>.
   - |x| and |z| can be 0. But |y| cannot be 0.

### PROOF IDEA
 - Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M&space;=&space;\{Q,&space;\Sigma,&space;\delta,&space;q_{1},&space;F\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M&space;=&space;\{Q,&space;\Sigma,&space;\delta,&space;q_{1},&space;F\}" title="\large M = \{Q, \Sigma, \delta, q_{1}, F\}" /></a> be a DFA that recognizes B.
 - W assign the pumping length p to be the `number of states` in M.
 - We show that any string s in A of least p may be broken into the three pieces `xyz` satisfying our condition.
> If there is no string of length p, then the theorem is *vacuously* true. Obviously, the three conditions hold for all strings of length at least p if there are aren't such strings.

![](https://lh3.googleusercontent.com/S1D3sJ64aex_mDNFicQRFoE5bnCif2EeSmye9WAFNs7j5Ft0_Xj9xzT36jRaIglunFl8OWqW9gqlrzfOg8lNAulOHZgbN6g5lSCT7GC22bl7T-ryzDesHlyNaSs9ya3HGjhry0OlUn2n1m8jAHbOMtW3YqB4HvObl-PPedsFIUrUeP3K1rVKgvl0Sn_1vqHNjsNvHCjf3YRBwASPDcR5-MoBUoBLUYoyhaoNQTAo61gzq9zNVWwZyvQsSn_VyNGcULzO8psbNEhHqjSwZQ1-arvOjisYiVY8ZQwUpCSNoFmEBPrWiVt9Mgp-MrG7qdvxg4CZRL0JxFdG7MHGsmcP5e_4rkrYH1GLjAFh9RcKDski-Q5gxFNwBJXtdbth9lm2C1rJ6Bx2fbse3PTptsR75DwKE8x8upFSu0a0SZCmRp7mNYki_b6UGGTTSIxXPXJgHjViIEgA7ha3CKW9n7spAFonEgVDZhd_tcv7ADNKhFv2BjABtoBtrLofESyZAgUrpfUmba3gVDV70lmJHcICydJBVXMpTpsNgPn6nzKjqcK8Tnsf2eY-fjFahtgg6Hd2aiKHrsqIGI81iCWwBxxFDFmEJ-uBuQuwaN3OB7qnzFCrAD-xDVT_GkuQf5ak1XsNXpX_fLALF4wuXV0mbK92orXSs4D5LG0OMpg3C8tK6yzmx1EBa4uskw=w498-h99-no)
\
&nbsp;
 - The sequence of states that the machine starts with s1 and ends with q13 which is an accept state.
 - If we let `n` be the `length of s`, then the `sequence of states` has length `n+1`.
 - Because n is at least p, then n+1 is definitely greater than p, the number of states of M.
 - Therefore the sequence must have a repeated state. 
 - This result is an example of the **pigeonhole** principle.
 - In the previous example, the repeated state is **q9**.\
 &nbsp;
 -  x is the part of s appearing before q9.
 - y is the part of s between the two appearances of q9.
 - z is the remaining part of s, coming after the second appearance of q9.\
 &nbsp;
 ![](https://lh3.googleusercontent.com/eSPnaCmEHs1E6r8glwruJrF3Zy5k2wWQFjsELDXBTxtkddyMSfgi1jOepj1gmbQ8mcJ6SBXDEBJy1pYDgWrgruCOwcYzA8WFF3jWbGxATc7DjAADTclb2wjORk7Gx3JuVFfxPrJZFijZTTdZUfqPuc9a0dok3H72ql79eMYu1aD88LcJDM75BFd1e2uzNS5L-TfmmilP873E_Vmghr01gLh7eNbD87Ngij60LQ16fjMLbcwRKVGhy6zfYwF1XA7IMM6baCS9H7DxEpIMVD_3UzJZsUzzfj5O6EtTpfhiP2LhJBBP7L_XsDFbindWcp8Jldkz_sy68KwnohKy5LCjt9p7469wdFBuo-7fzcmEz_Ee_i1ZDcwVFEUAiweCQ644iNVi3P7TLWcRA9FgoFOPCEAzGpu37PZaV8D3W9ZLf3coj2GrUbMX42pzVqDUwLJ3J5pEt7wL1AWuRJEVq5yRRGw9hkjmF-f_P4fqxodHyMR06Kp2COKKb-P97paYlRrUFU-xKt4taWc8tBk1cxr3O-Fid10ImxKjzu61nEfdysTIyjAu1ZurhKPEkkHx9MAYt8rZ7inuw5BG6h2WCdUONkYH3E1DlF2rF5_arnMTgPBitL5EoOMSo2UnauXXQBJ1n91DAKsyq4mMe1Re3qnafXTZs8EaXhtQBhONQmH8tKXeVzQNut93Yw=w749-h318-no)
\
 &nbsp;
 - If we repeat the y several times, we still start from q9 and end at q9, and the states in the between are not important. If we repeat it 0 times, the string is divided as xz which is also accepted because it ends with the accept state.
 - In this case, the length of y > 0.
 - In order to get condition 3, we make sure that q9 is the first repetition in the sequence. By the pigeon hole principle, the first p + 1 states must contain a repetition. Therefore, |xy| <= p.\
 &nbsp;
 ### PROOF
  - Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M&space;=&space;\{Q_{1},&space;\Sigma,&space;\delta_{1},&space;q_{1},&space;F\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M&space;=&space;\{Q_{1},&space;\Sigma,&space;\delta_{1},&space;q_{1},&space;F\}" title="\large M = \{Q_{1}, \Sigma, \delta_{1}, q_{1}, F\}" /></a> be a DFA recognizing A.
  - We assign the pumping length to be the `number of states` of M.
  - Let s = s1s2s3..sn be a string of length n, where n>=p.
  - Let r1, r2, r2, rn+1 be the the sequence of states that M that M enters while processing s, so <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_{i&space;&plus;1}&space;=&space;\delta_{r_{i},&space;s_{i}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;r_{i&space;&plus;1}&space;=&space;\delta_{r_{i},&space;s_{i}}" title="r_{i +1} = \delta_{r_{i}, s_{i}}" /></a> for 1 <= i <= n.
  - This sequence has length n+1, which is at least p+1 elements.
  - Among the `first p+1` elements in the sequence, `two` must be the `same state`, by the `pigeonhole principle`. 
  - We call the first of these <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_{j}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;r_{j}" title="r_{j}" /></a>.
  - We call the second of those <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_{l}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;r_{l}" title="r_{l}" /></a>.
  - Because <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_{l}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;r_{l}" title="r_{l}" /></a> occurs among the first p+1 places in a sequence starting at <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_{l}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;r_{l}" title="r_{l}" /></a>, we have l<=p+1.
  - Now, let's take x = s1...sj-1, y = sj...sl-1, and z = sl...sn.
  - As x takes M from r1 to rj, y takes M from rj to rj, and z takes M from rj to rn+1 which is an accept state.
  - We know that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;j&space;\neq&space;l" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;j&space;\neq&space;l" title="j \neq l" /></a>, and thus |y| > 0.
  - We also know that l <= p +1, so |xy| <= p.

### USING THE PUMPING LEMMA
 - To use a pumping lemma to prove that a language is nonregular, first assume that is regular in order to obtain the **contradiction**.
 - Then, use the pumping lemma to guarantee the existence of a pumping length p such that all strings of length p or greater in B can be pumped.
 - Next, find a string in B that has length *p* or greater but that cannot be pumped.
 - Finally, demonstrate that *s* cannot be pumped by considering all ways of dividing s into x, y and z, and, for each division, finding a value of *i* such that where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;xy^ix&space;\notin&space;B" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;xy^ix&space;\notin&space;B" title="xy^ix \notin B" /></a>.
 - The existence of S contradicts the pumping lemma if B were regular.
 - Hence B cannot be regular.



