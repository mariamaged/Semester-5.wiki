# Computation Chapter 3
## 3.1 Turing Machines
 - The Turing machine model uses an `infinite tape` as its `unlimited memory`.
 - It has a `tape head` that can `read` and `write` symbols and `move around` on the tape.\
&nbsp;
 - Initially, the tape contains only the **input string** and is **blank** everywhere else.
 - If the machine needs to store information, it may write this information on the tape. 
 - To read the information that it has written, the machine can move its head back over it.\
&nbsp;
 - The machine continues computing until it decides to produce an **output**.
 - The outputs ***accept*** and ***reject*** are obtained by entering `designated accepting state` and `designated rejecting state`.
 - If it doesn't enter an accepting or rejecting state, it will **go on forever**, never halting.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/Rrf8ZkYJIJrGT8UIL95vzSfjDRJVdONHvmVSLSu34wvkDvHU3srXK6Ylct0zw0XcxWIUHPHQR8g)

\
 &nbsp;
 - The following list summarizes the differences between finite automata and Turing machines.
   1. A Turing machine can move both write on the tape and read from it.
   2. The read-write head can both to the left and to the right.
   3. The tape is infinite.
   4. The special states for rejecting and accepting take effect immediately.\
&nbsp;
### Example
#### Language
![enter image description here](https://lh3.googleusercontent.com/RSCJ0vU7AqVLTVji4Py1-I59fEaf8f742-1-jES6_K4i9G8VaQZr2GLjfr6A77VUMPgdGP1kSOLd)\
&nbsp;
#### Algorithm
1. `Zig-zag` across the tape to `corresponding positions` on `either side` of the # symbol to check whether these positions contain the `same symbol`. 
2. If they do not, or if no # is found, *reject*.
3. Cross off symbols as they are checked to keep track of which symbols correspond.
4. When all symbols to the left of the # have been crossed off, check for the remaining symbols to the right of the #. If any symbols remain, *reject*; otherwise *accept*.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/HbR4BhZYA8WSZDdlDXvpPTQrN2I3cChkrJbPLtY9HXdheop9IxnugrBlo1mXZlKho4hZGuEfdxdu)

### FORMAL DEFINITION OF A TURING MACHINE
![enter image description here](https://lh3.googleusercontent.com/0jZ8olTIRIXlKqxcuomrc5VBp5PmJThwvDlrQMi2bxLJ8BsSn-Jfywlb1VPXeWaB7tR-GJ361e2L)

> The transition function <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta" title="\large \delta" /></a> takes the form: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;Q&space;X\Gamma&space;\rightarrow&space;QX\Gamma&space;X\{L,R\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;Q&space;X\Gamma&space;\rightarrow&space;QX\Gamma&space;X\{L,R\}" title="\large Q X\Gamma \rightarrow QX\Gamma X\{L,R\}" /></a>.

> That is when the machine is in a certain state `q` and and the head is over the tape square containing the symbol `a`, and if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta(q,a)&space;=&space;(r,b,L)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta(q,a)&space;=&space;(r,b,L)" title="\large \delta(q,a) = (r,b,L)" /></a>, the machine writes the symbol `b` replacing a and goes to state `r`.

> The third component is either L or R and indicates whether the head moves to the left or right after writing.

### Computation
1. Initially, it receives it input as <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w=w_1w_2w_3...w_n&space;\in&space;\Sigma^*" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w=w_1w_2w_3...w_n&space;\in&space;\Sigma^*" title="\large w=w_1w_2w_3...w_n \in \Sigma^*" /></a> on the leftmost *`n`* squares of the tape, and the rest of the tape is blank.
2. The head starts on the leftmost square of the tape.
3. The first blank appearing on the tape marks the end of the input.
4. Once M has started, the computation proceeds according to the rules described by the transition function.
5. If M ever tries to move its head to the left of the left-hand end of the tape, the head stays in the same place for that move, even though the transition function indicates L.
6. The computation continues until it enters either the accept or reject states at which points it halts.  If neither occurs, M goes on forever.\
&nbsp;
#### Configuration
 - As a Turing Machine computes, changes occur in the `current state`, the `current tape contents` and the `current head location`.
 - **Configuration:** a setting of these three items.
 - For a state *`q`* and two strings *`u`* and *`v`* over the tape alphabet <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Gamma" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\Gamma" title="\large \Gamma" /></a> we write `uqv`for the configuration where the current state is *q*, the current tape contents is *uv*, and the current head location is the `first symbol` of *v*.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/YnITVeBgAyoNwSEWbjPQYuTpOXdev7Q3wMg7xLuYQs9q0ZujiZ1OedAHJyA0JF7bVQQ9qZvpFyNC)
\
&nbsp;
 - Say that configuration <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> ***yields*** configuration <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2" title="\large C_2" /></a> if the turing machine can `legally` go from <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> to <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2" title="\large C_2" /></a> in a `single step`.
 - Suppose that we have *a*, *b*, *c* in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Gamma" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\Gamma" title="\large \Gamma" /></a>, as well as *u*, and *v* in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Gamma^*" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\Gamma^*" title="\large \Gamma^*" /></a> and states <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_i" title="\large q_i" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_j" title="\large q_j" /></a>:
   - In that case <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;uaq_ibv" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;uaq_ibv" title="\large uaq_ibv" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;uq_jacv" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;uq_jacv" title="\large uq_jacv" /></a> are two configurations.
   - Say that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;uaq_ibv" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;uaq_ibv" title="\large uaq_ibv" /></a>  ***yields*** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;uq_jacv" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;uq_jacv" title="\large uq_jacv" /></a>  if in the transition function <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta_{q_i,b}&space;=&space;(q_j,c,L)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta_{q_i,b}&space;=&space;(q_j,c,L)" title="\large \delta_{q_i,b} = (q_j,c,L)" /></a>.
   - This handles the case when the turing machine moves `leftward`.
   - For a `rightward` move, say that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;uaq_ibv" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;uaq_ibv" title="\large uaq_ibv" /></a> ***yields*** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;uacq_jv" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;uacq_jv" title="\large uacq_jv" /></a> if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta(q_i,a)&space;=&space;(q_j,c,R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta(q_i,a)&space;=&space;(q_j,c,R)" title="\large \delta(q_i,a) = (q_j,c,R)" /></a>.
- Special cases occur when the head is at one of the ends of the configuration.
   - For the left-hand end, the configuration <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_ibv" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_ibv" title="\large q_ibv" /></a> ***yields*** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_jcv" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_jcv" title="\large q_jcv" /></a> if the transition is left-moving (because we prevent the machine from going off the left-hand end of the tape).
   - For the right hand ends, the configuration <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;uaq_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;uaq_i" title="\large uaq_i" /></a> is equivalent to <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;uaq_i\textvisiblespace" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;uaq_i\textvisiblespace" title="\large uaq_i\textvisiblespace" /></a> because we assume that blanks follow the part of the tape represented in the configuration.
-  **Start Configuration:** of M on input w is the configuration <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_0w" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_0w" title="\large q_0w" /></a>, which indicates that the machine is in the start state <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_0" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_0" title="\large q_0" /></a> with its head at the leftmost position on the tape.
- **Accepting Configuration:** has the state <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_{accept}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_{accept}" title="\large q_{accept}" /></a>.
- **Rejecting Configuration:** has the state <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_{reject}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_{reject}" title="\large q_{reject}" /></a>.
-  ***Halting configurations:*** accepting and rejecting configurations do not yield further configurations.

#### Types of Turing Machines
> The `collection of strings` that M `accepts` is ***the language of M***, or the ***language recognized by M***.

![enter image description here](https://lh3.googleusercontent.com/vdoPUYK1hZGJxi9bMITxZBp7yp5SpO29pmCZcuhNrgcglzxoM5uQZa0j9ie5lAQW6dVbqXPDd7S4)\
&nbsp;
 - A Turing machine M can fail to accept an input by (1) entering the <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_{reject}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_{reject}" title="\large q_{reject}" /></a> state and rejecting, or (2) by looping.
 - Sometimes distinguishing a machine that is looping from one that is merely taking a long time is difficult.\
 &nbsp;
 - For this reason, we prefer Turing machines that **halts on all inputs**; such machines never loop.
 - These machines are called ***deciders*** because they always make a decision to accept or reject.
 - A **decider** that recognizes some language also is said to **decide** that language.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/0bvqKZmWC5JrSqTcWBbwsfx9pCOMAddDLU8VrEngR0y38ltpe3BQA1gg4ODZ_Rfq_fn74yt8SeOC)
## Examples
### Example 1
#### Language 
- Turing machine M2 **decides** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;=\{0^{2^n}|n>=0\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;=\{0^{2^n}|n>=0\}" title="\large A =\{0^{2^n}|n>=0\}" /></a>, the language consisting of all strings of 0s whose length is a power of 2.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/dCVNgXVTQv7p4lrOwXCdjT9tgqb5pVuDSvJZ017QnjSS6EzImJKSKMhYWyuSZZPX-WA81SdV0vVN)\
&nbsp;
 - Each iteration of stage 1 cuts the number of 0s by `half`.
 - As the machine sweeps across the tape in stage 1, it keeps track of whether the `number of 0s` seen is `even` or `odd`.
 - If that number is odd and greater than 1, the original number of 0s seen in the input is could not have been a power of two.
   - Therefore, the machine rejects this instance.
 - However, if the number of 0s seen is 1, the original number must have been a power of two.

#### Formal Description
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_2&space;=&space;\{Q,\Sigma,\Gamma,\delta,q_1,q_{accept},q_{reject}\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_2&space;=&space;\{Q,\Sigma,\Gamma,\delta,q_1,q_{accept},q_{reject}\}" title="\large M_2 = \{Q,\Sigma,\Gamma,\delta,q_1,q_{accept},q_{reject}\}" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/9SNWzkCIiLQEMJpcM8D2SMMegbN2cl9SdiUSXTU1B7cdTqpUQmao2cxEWeMQsaacVzrfqkuq5_Fw)
#### State Diagram
![enter image description here](https://lh3.googleusercontent.com/5B2xbxevR04_oGogdMo2BPeoVr6LWKbThdUQDKYQKwrVR_BQnM2oG84ukyBt7-mqdXUSin_x6uOZ)\
&nbsp;
 - This machine begins by writing a **blank symbol** over the leftmost 0 on the tape so that it can **find** the **left-hand end** of the tape in stage 4.
   - Whereas we would normally use a more suggestive symbol suchas `#` for the left-hand `delimiter`, we use the blank symbol to keep the tape alphabet, and hence the state diagram small.

### Example 2
#### Language
- Turing machine M1 **decides** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{w\&hash;w|w&space;\in&space;\{0,1\}^*\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{w\&hash;w|w&space;\in&space;\{0,1\}^*\}" title="\large \{w\#w|w \in \{0,1\}^*\}" /></a>, the language consisting of strings that are repeated and separated with a hashtag symbol.
#### Formal Description
![enter image description here](https://lh3.googleusercontent.com/0Y3kZjqyKYth3EjFrXdK2sPJOE3X7gPriteQdcqdT5eeynxS1Qj5NdY_bAVY2VyHEpCzWkXi482e)
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_2&space;=&space;\{Q,\Sigma,\Gamma,\delta,q_1,q_{accept},q_{reject}\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_2&space;=&space;\{Q,\Sigma,\Gamma,\delta,q_1,q_{accept},q_{reject}\}" title="\large M_2 = \{Q,\Sigma,\Gamma,\delta,q_1,q_{accept},q_{reject}\}" /></a>.\
&nbsp;
#### State Diagram
![enter image description here](https://lh3.googleusercontent.com/7m2GIZltY3Z5o71oSRLgMNJB7CPQUttMOfKdBNSThddEDJmxKL8rbpj8Tr__R5JF0RIbga3P3rhn)\
&nbsp;
 - Code for visualization: 
```python
input: '00a00'
blank: ' '
start state: q1
table:
  q1:
   a: {R: q8}
   0: {write: x, R: q2}
   1: {write: x, R: q3}
  q2:
    0: {write: 0, R: q2}
    1: {write: 1, R: q2}
    a: {R: q4}
  q3:  
    0: {R: q3}
    1: {R: q3}
    a: {R: q5}
  q4:
    x: {R: q4}
    0: {write: x, L: q6}
  q5:
    a: {R: q5}
    1: {write: x, L: q6}
  q6:
    0: {L: q6}
    1: {L: q6}
    x: {L: q6}
    a: {L: q7}
  q7:
    0: {L: q7}
    1: {L: q7}
    x: {R: q1}
  q8:
    x: {R: q8}
    blank: {R: q-accept}
  q-accept: ```
  ````
 - To simplify the figure, we don't show the reject state or the transitions going to the reject state.
 - Those transitions occur **implicitly** whenever a state `lacks` an outgoing transition for a particular symbol. 
 - Thus, because in state q5 no outgoing arrow with a #is present, if a # occurs under the head when the machine is in state q5, it goes to state q-reject.
### Example 3
#### Language
 - Turing machine M3 **decides** the language <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C&space;=&space;\{a^jb^kc^l|j&space;xk&space;=&space;l$&space;and&space;$j,k,&space;l>=1\}$" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C&space;=&space;\{a^jb^kc^l|j&space;xk&space;=&space;l$&space;and&space;$j,k,&space;l>=1\}$" title="\large C = \{a^jb^kc^l|j xk = l$ and $j,k, l>=1\}$" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/9GPJcb-QMnCn5dWbDnxxTHR81iqCDdoUHJ-tdn8TVwJISChH20CZ43rnPBSsEOnUacMG149VAvEW)\
&nbsp;
 - In **stage 1**: 
   - The machine operates like a `finite automaton`.
   - No writing is necessary as the head moves from `left to right`, keeping track by `using its states` to determine whether the input is in `proper form`.
 - In **stage 2**:
    - One technique that allows the machine to find the left-hand end of the tape is for it to mark the leftmost symbol in some way when the machine starts with its head on that symbol.

### Example 4
 - Turing machine M4 **decides** the language <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;E&space;=&space;\{\&hash;x_1\&hash;x_2\&hash;x_3\&hash;x_4...x_l|$&space;each&space;x_i&space;$&space;\in&space;\{0,1\}^*&space;$&space;and&space;$x_i&space;\neq&space;x_j&space;$&space;for&space;$&space;i&space;\neq&space;j\}$" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;E&space;=&space;\{\&hash;x_1\&hash;x_2\&hash;x_3\&hash;x_4...x_l|$&space;each&space;x_i&space;$&space;\in&space;\{0,1\}^*&space;$&space;and&space;$x_i&space;\neq&space;x_j&space;$&space;for&space;$&space;i&space;\neq&space;j\}$" title="\large E = \{\#x_1\#x_2\#x_3\#x_4...x_l|$ each x_i $ \in \{0,1\}^* $ and $x_i \neq x_j $ for $ i \neq j\}$" /></a>.
 - Machine M4 works by comparing x_1 with x_2 through x_l, then by comparing x_2 with x_3 through x_l and so on.
 - It is solving what is called ***element distinctness problem***.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/AcrHfoE-G8b5CZWOyaFTQ1SnWBK1PpQWuWyiXP7DnCJvG71vo5aFZ4FcFXckjY_xqXkDSV-F6KRK)
\
&nbsp;
# Variants of Turing Machines
 - The **original model** and its **reasonable variants** all have the **same power** - they **recognize** the **same class of languages**.
 - **Robustness**: invariance to certain changes .
## MULTITAPE TURING MACHINE
 - An ordinary Turing machine with `several tapes`.
 - Each tape has its `own head` for reading and writing.
 - Initially, the `input` appears on the `first tape`, and the `others` start out `blank`.
 - The transition function is changed to allow for reading, writing, and moving the heads on some or all of the tapes simultaneously.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/mhcNem1HdzG71Kai7SF5knENTtNu9Y4O879ms7YousYMRMy6DHUsPRbIpBHiYEcLWTqfsuFGoNYr)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/dc9HJwtBNkLhL9CH-_CHpQQXmobF2fFtdF-mAwz_BWromEfUyQkozv7a8EBfRSQXUFNKLJpogUYo)\
&nbsp;
#### THEOREM
 - Every multitape Turing machine has an equivalent single-tape Turing machine.
#### PROOF IDEA
 - We show how to convert a multitape TM *M* to an equivalent single-tape TM *S*. The key idea is to show how to simulate *M* with *S*.
 1. Say that *M* has *k* tapes.
 2. Then *S* simulates the effect of *k* tapes by storing their information on its single tape.
 3. It uses the new symbol **#** as a **delimiter** to separate the contents of the different tapes.
 4. In addition to the contents of the tapes, *S* must keep track of the location of the heads. It does so by **writing** a **tape symbol** with a **dot above it** to mark the place where the head on that tape would be.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/5VecfvSeK6r52FdJIlOzPLqSWwXsHR_s_3TqhvfC1qnmI3HyQhbLWn3cgQ0pWbZ7ozTORPSoPXhf)\
&nbsp;
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;=&space;$&space;on&space;Input&space;$&space;w=w_1...w_n:" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;=&space;$&space;on&space;Input&space;$&space;w=w_1...w_n:" title="\large S = $ on Input $ w=w_1...w_n:" /></a>\
&nbsp;
1. First *S* puts its tape into the format that represents all *k* tapes of *M*. The formatted tape contains:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Tq_u_6ZOmzphmBZjB1O1Nb8tzOPxTkyebexwtLhpL-XjZIInjpyoiNm9jcNZSKY0fhal0vBl9Vlv)
2. To simulate a single move, *S* scans its tape from the first **#**, which marks the left-hand end, to the (k+1)st **#**,which marks the right-hand end, in order to determine the symbols under the virtual heads. Then S makes a second pass to update the tapes according to the way that *M*'s transition function dictates.
3. If at any point S moves one of the virtual heads to the right onto a **#**, this action signifies that *M* has moved the corresponding head onto the previously unread blank portion of that tape. So *S* **writes a blank symbol on this tape cell** and **shifts the tape contents**, from this cell into the rightmost #, one unit to the right.

### Corollary 3.15
 - A language is Turing recognizable is and only if some multitape Turing machine recognizes it.
#### PROOF
 - A Turing-recognizable language is recognized by an ordinary single tape Turing machine, which is a special case of a multitape Turing machine. 
 - This proves **one direction** of this corollary.

## NONDETERMINISTIC TURING MACHINE
 - At any `point in a computation` the `machine may proceed` according to `several possibilities`.
 - The **transition function** for a nondeterministic function has the form:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/eJEnqFUv7U99IwvEYhwlSfGQZ1kfcNZ052PVV630_WhMrjJkZTYAyMw2KkEhUe9AlRmZHlq1Q1ZQ)\
&nbsp;
 - The computation of a non-deterministic Turing machine is a `tree` whose `branches` correspond to `different possibilities` for the machine.
 - If some branch of the computation leads to the `accept state`, the machine `accepts the input`.
#### THEOREM 3.16
 - Every deterministic Turing machine has an equivalent deterministic Turing machine.
#### PROOF IDEA
 - We can simulate any nondeterministic TM *N*  with a deterministic TM *D*. 
 - The idea behind the simulation is to have *D* try all possible branches of *N*'s nondeterministic computation. 
 - If *D* ever finds the accept state on one of these branches, *D* accepts.
 - Otherwise, *D*'s computation will not terminate.\
&nbsp;
 - A bad idea is to have *D* explore the tree by using **depth-first search**.
    - **Depth-first search strategy:** goes all the way down one branch before backing up to explore other branches.
   - If *D* were to explore the tree in this manner, *D* could go on forever down one infinite branch and miss an accepting configuration on some other branch.
 - We design *D* to explore the tree by using **breadth-first search**.
   - **Breadth-first search strategy:** explores `all the branches` to the `same depth` before going on to `explore any branch` to the `next depth`.
   - This method guarantees that *D* will visit every node in the tree until it encounters an accepting configuration.

#### PROOF
 - The simulating deterministic *D* has **three tapes**.
 - This arrangement is equivalent to having a **single tape**.\
&nbsp;
 - ***First tape:*** always contains the input string and is never altered.
 - ***Second tape:*** maintains a copy of *N*'s tape on some branch of its nondeterministic computation.
 - ***Thirds tape:*** keeps track of *D*'s location in *N*'s nondeterministic computation computation tree.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Op6XGIWMUAzn1altji8Pve7XyNXz2dWZ68ncNDtEN554xbnz2aMl9v93HNwhqxCfofyBRgSLEg4w)\
&nbsp;
 - Every node in the tree can have at most *b* children, where *b* is the size of the largest set of possible choices given by *N*'s transition function.
 - To every `node` in the tree we assign an `address` that is a `string` over the alphabet <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma_b&space;=&space;$&space;\{1,2,..,b\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\Sigma_b&space;=&space;$&space;\{1,2,..,b\}" title="\large \Sigma_b = $ \{1,2,..,b\}" /></a>.
> We assign the address 231 to the `node we arrive at` by `starting at the root`, going to its 2nd child, going to the node's 3rd child, and finally going to the node's 1st child.
 - Each symbol in the string --> tells us which choice to make next when simulating a step in one branch in *N*'s non-deterministic computation. 
 - Sometimes a symbol may not correspond to any choice if too few choices are available for a configuration.
 - In that case the address is invalid and doesn't correspond to any node.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/5nY_WfaNsHCha5FLP0l84Ya732Xb19k6t57C5JlGVRqB7jHP13JzuzCf3XW6OBlkfV0lDc92_Hmu)

### Corollary 3.18
 - A language is Turing-recognizable if and only if some non-deterministic Turing machine recognizes it.
### Proof
 - Any deterministic Turing machine is automatically a non-deterministic Turing machine.
 - One direction of the theorem follows.

## Enumerators
 - Some people use the term *recursively enumerable language* for Turing-recognizable language.
 - The term originates from a type of Turing machine variant called **enumerator**.
    - Loosely defined, an enumerator is a Turing machine with an `attached printer`.
    - The Turing machine can use that printer as an `output device` to `print strings`.
    - Every time the Turing machine wants to add a string to the list, it `sends the string to the printer`.
    - An enumerator *E* starts with a `blank input tape`.
    - If the enumerator doesn't halt, it may print an `infinite list of strings`.
    - The language enumerated by *E* is the collection of all the strings that it eventually prints out.
    - Moreover, *E* may generate the strings of the language in any order, possibly with repetitions. \
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/fzE2STxQU8qmowNB9bAySuEql72VW9NwXr5hYXXQctguG1n-us3INe3vi0wZmh3JN0QZrjPzJS8m)

### THEOREM 3.21
- A language is Turing-recognizable if and only if some enumerator enumerates it.
### PROOF
- First we show that if we have an enumerator *E* that enumerates a language *A*, a TM *M* recognizes it.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/jnYtZPwC_42SAYt--VOOrR-i9t07WpBF8SYvaWbbcxqoTm2RjGXfoA5GmSDusWRrY-KrF9eGkeOz)\
&nbsp;
 - Clearly, *M* accepts those strings that appear on *E*'s list.\
&nbsp;
 - If TM *M* recognizes a language *A*, we can construct the following enumerator *E* for *A*. 
 - Say that s1, s2, s3...is the list of possible strings in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma^*" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\Sigma^*" title="\large \Sigma^*" /></a>.
 - If *M* accepts a particular string *s*, eventually, it will appear on the list of the strings generated by *E*.
 - In fact, it will appear on the list infinitely many times because *M* runs from the beginning on each string for each repetition of step 1.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/1UNdSFzujQnmGqPoS2wjLdH9W260WssIeOAgzugpbtqZdXYOxVxMQ3siBar79uPNqq4ptt33QUQw)

## 3.3 THE DEFINITION OF AN ALGORITHM
- An *algorithm* is a `collection` of `simple instructions` for `carrying out tasks`.
### Hilbert's problems
 - **Polynomial:** **sum** of terms, where each **term** is a **product** of **certain variables** and a **constant** called **coefficient**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Y_2rcuybbxg0tBtg4UOgGa58gNXn_-o1BFiK9nwFjEiowETwxiD0m3M5V6CIqqUuyLIANk3YSthD)
is a polynomial with four terms over the variables x,y and z.
 - For this discussion, we consider only coefficients that are `integers`.
 - **Root:** of a polynomial is is an `assignment of values` to its variables so that the value of the polynomial is `0`.
 - Some polynomials have an `integral root` while other do not.
 - No algorithm exists for the task of testing whether a polynomial has an integral root; it is algorithmically unsolvable.\
&nbsp;
 - **Church** used a `notational system` called the `lamda calculus` to define algorithms.
 - **Turing** did it with his `machines`.
 - These two definitions were shown to be equivalent.
 - This connection between the `informal notion of algorithms` and the `precise definition` has come to be called the ***Church-Turing thesis***.\
&nbsp;
- Hilbert's tenth problems asks in essence whether the set *D* is `decidable`. 
- The answer is **negative**.
- In contrast we can show that *D* is `Turing-recognizable`. \
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/oIEkqOxb5VQZa4SmoxkdKoHVli_mPyAnnsjhLlpVB7wjvD79xefP6IsIA02otaPycFB6vMf_AdQz)\
&nbsp;
 - Let's consider a analog to the Hilbert's tenth problem for polynomials that have a single variable, such as <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;4x^3-2x^2&plus;x-7" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;4x^3-2x^2&plus;x-7" title="\large 4x^3-2x^2+x-7" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/IDXujS_T_avfTwlyo9rH0jjxgYKIpGXhUadh3Qf-x6piinAkWPO2lx62mHh3LRBfvlyIEIbrB7TK)\
&nbsp;
 - Here is a TM <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> that recognizes <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;D_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;D_1" title="\large D_1" /></a>:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/OMMrGwaw24p-qXf7HJF5C4GS2LIMku5UM1QrrBvuTnGE9jspqOYvj6pi2SJVGxTSGAR6R_1F7HlN)\
&nbsp;
 - If *p* has an integral root, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> eventually will find it and accept the polynomial.
 -   If *p* doesn't have an integral root, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> will run forever.
 - For the multivariable case, we can present a similiar TM *M* that recognizes *D*.
 - Here, *M* goes through all possible settings of its variables to integral values.\
 &nbsp;
  - Both M and M1 are `recognizers` but `not deciders`.
  - We can convert M1 to be a decider for D1 because we can calculate `bounds` within which the roots of a single variable polynomial must lie and restrict the search to these bounds.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/T0i0_fJQc08QxodQ6nQVrZFlMDwrHLZA4mggyd2gLpVw1MNgTI7APLweaT-VD99A7wE_vSRLMyxr)\
&nbsp;
 - **k:** number of terms.
 - **cmax:** the coefficient with the largest absolute value.
 - **c1:** the coefficient of the highest order term.\
&nbsp;
 - If a root is not found within these bounds, the machine *rejects*.
 - **Matijasevic's** theorem show that calculating such bounds for `multivariable` polynomials is -->  `impossible`.

### TERMINOLOGY FOR DESCRIBING TURING MACHINES
> What is the right level of detail to give when describing such algorithms?
 - ***Formal description:*** -->
    - Spells out in full the Turing machine's `(1) states`, `(2) transition function`, `(3) and so on`.
    - It is the `lowest`, `most detailed` level of description.
 - ***Implementation description:*** -->
    - A higher level of description.
    - In which we use English `prose` to describe the way that the Turing machine `moves its head` and the way it `stores data` on the tapes.
  - ***High-level description:*** -->
    - Wherein we use English `prose` to describe an algorithm, ignoring the implementation details.
    - At this level we do not need to mention how the machine manages its tape or head.\
&nbsp;
 - The input to a Turing machine is always a `string`.
 - If we want to provide an object other than a string as input, we must first represent that object as a string.
 - Strings can easily represent `polynomials`, `graphs`, `grammars`, `automata`, and `any combination` of these objects.
 - A Turing machine may be programmed to decode the representation so that it can be interpreted in the way we intend.
 - Our notation for the encoding of an object O into its representation as a string is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;<O>" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;<O>" title="\large <O>" /></a>. \
&nbsp;
### EXAMPLE 3.23
 - Let A be the language consisting of all strings representing `undirected graphs` that are `connected`.
 - Recall that a graph is ***connected*** if every node can be reached from every other node by traveling along the edges of the graph.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/I2n1dZsglCiuTIhP1jgDD-m-AZ9WLKS2WqULyIU754pMszgJpkUBhqu2ZNuKGnoxrzHZprHzWTXT)\
&nbsp;
#### High-Level Description
![enter image description here](https://lh3.googleusercontent.com/bRH4TSGtL9oxmHpBRc-ObJkx-ofXiWIZ7w3bOH61QAI52l4c7tuXhY4af6EbAmucnUCqLK1j_llo)
#### Implementation Description
![enter image description here](https://lh3.googleusercontent.com/YXRkaBp2G-ls1EvIu8AGP8iIIY3qo6D2pFIzGJClXnyrsCqDe3rE6ViXjqQcBMBQe38uoRZEyZoU)
 - **Encoding -->** 
    - A list of nodes of G followed by a list of edges of G.
    - Each node is a decimal number.
    - Each edge is the pair of decimal numbers that represent the nodes at the two endpoints of the edge.
 - **Stage 1:** *M* marks the first node with a dot on the leftmost digit.
 - **Stage 2 -->**
   - M scans the list of nodes to find an undotted node <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_1" title="\large n_1" /></a> and <u>underlines</u> it.
   - Then, M scans the list again to find a dotted node <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_2" title="\large n_2" /></a> and <u>underlines</u> it as well.
 - **Stage 3 -->**
    - *M* scans the list of edges.
    - For each edge, *M* tests whether the two underlined nodes <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_1" title="\large n_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_2" title="\large n_2" /></a> are the ones appearing in that edge.
    - If they are, *M* dots <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_1" title="\large n_1" /></a>, removes the underlines, and goes on from the beginning of stage 2.
    - If they aren't, *M* checks the next edge on the list.
    - If there are no more edges, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{n_1,&space;n_2\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{n_1,&space;n_2\}" title="\large \{n_1, n_2\}" /></a> is not an edge of *G*.
    - Then *M* removes the underline from  <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_2" title="\large n_2" /></a> to the next dotted node and now calls this node <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_2" title="\large n_2" /></a>.
    - It repeats the steps as before to check whether the new pair is an edge.
    - If there are no more dotted nodes, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_1" title="\large n_1" /></a> is not attached to any dotted nodes.
    - Then *M* sets the underlines so that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_1" title="\large n_1" /></a> is the next undotted node and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_2" title="\large n_2" /></a> is the first dotted node and repeats the steps in this paragraph.
    - If there are no more undotted nodes, *M* has been unable to find any new nodes to dot, so it moves to stage 4.
- **Stage 4 -->**
  - *M* scans the list of nodes to determine whether all are dotted.
  - If they are, it enters the accept state.
  - Otherwise, it enters the reject state.