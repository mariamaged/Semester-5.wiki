
# Chapter 4 - Decidability
> Knowing when a problem is algorithmically unsolvable *is* useful because then you realize that the problem must be simplified or altered before you can find an algorithmic solution.

## 4.1 Decidable Languages
### DECIDABLE LANGUAGES CONCERNING REGULAR LANGUAGES
 - *Acceptance problem for DFAs*:
   - Testing whether a particular deterministic finite automaton accepts a given string can be described as a language <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{DFA}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{DFA}" title="\large A_{DFA}" /></a>.
   - The language contains all the encodings of all DFAs together with strings that the DFAs accept.
   - Showing that the language is decidable is the same as showing that the computational problem is decidable.

![enter image description here](https://lh3.googleusercontent.com/XXreNc4ETl78egEOfAnwtMm0AfE0E3zc7oCHxEg8anZfHNJUcRmahpMILEw0h243I6yWxoKUbgZg)
 - *Acceptance problem for NFAs*:
 
 ![enter image description here](https://lh3.googleusercontent.com/laTqPwe4FmrjXyGblWEQ27pNyPhMCra9GPAWGwfK15RbdVJts9AkYVvUhBMbWEdc7HdBss3g7cmw) 

 - *Generating problem for regular expressions:*
 
 ![enter image description here](https://lh3.googleusercontent.com/3Pf0a1GhumyLKUP54nqLGDWMZ-QozH-rMmLLwmq96HWmprLEOg2KcGKZFXh3ccxtsndfRc44dWPW)
  - *Emptiness testing problem for DFAs:*
    - We must determine whether a finite automaton accepts any strings at all.

![enter image description here](https://lh3.googleusercontent.com/iUk1yM_dTJIZkSYVitDcaCbxi0XpBmFUBu9h78E833avxsOa-NcdCxltxs0C9aTudmm4_QLCF2cv)

 - *Similarity of DFAs languages problem:*
   - Determining whether two DFAs recognize the same language.


#### THEOREM 4.1
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{DFA}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{DFA}" title="\large A_{DFA}" /></a> is a decidable language.
#### PROOF IDEA
- We simply need a TM *M* that decides <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{DFA}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{DFA}" title="\large A_{DFA}" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/qb75VF-W0dgRTym7JjrG4XE9BkNApH3NPKwKsHwqY0Hk5XeQbhIcevuoZ6NwdPNY-q8yERN0CPlA)
#### PROOF
- Let's examine the input <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;<B,&space;w>" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;<B,&space;w>" title="\large <B, w>" /></a>.
- It is a representation of a DFA *B* together with a string *w*.
- One reasonable representation of *B* is simply a list of its five components: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;Q,&space;\Sigma,&space;\delta,&space;q_{0}&space;$&space;and&space;$&space;F" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;Q,&space;\Sigma,&space;\delta,&space;q_{0}&space;$&space;and&space;$&space;F" title="\large Q, \Sigma, \delta, q_{0} $ and $ F" /></a>.
- When *M* receives its input, *M* first determines whether it `properly represents` a DFA *B* and a string *w*.
  - If not, *M* **rejects**.\
&nbsp;
 - Then *M* carries out the simulation directly. 
 - It keeps track of *B*'s current's state and *B*'s current input position in the input *w* by writing this information down on its tape.
 - Initially, *B*'s current state is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;q_0" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;q_0" title="\large q_0" /></a> and *B*'s current input position is the leftmost symbol of *w*.
 - The states and position are updated according to the specified transition function <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta" title="\large \delta" /></a>.\
 &nbsp;
> When *M* finishes processing the last symbol of *w*, *M* **accepts** the input if *B* is in an accepting state; *M* **rejects** the input if *B* is in a nonaccepting state.

#### THEOREM 4.2
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{NFA}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{NFA}" title="\large A_{NFA}" /></a> is a decidiable language.
#### PROOF IDEA
 - We simply needs a TM that decides <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{NFA}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{NFA}" title="\large A_{NFA}" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/jBJVrM84Y_n5fU_yKcZyc_I7mO7xMFEVgIOyNCHgF1Gc-QvhCWzYrsrpq7CcN-P8lwhy3x_klMsj)

#### THEOREM 4.3
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{REX}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{REX}" title="\large A_{REX}" /></a> is a decidable language.
#### PROOF IDEA
![enter image description here](https://lh3.googleusercontent.com/D9uVyCc4JVTREFoz9hurEEAulRCQzKRd1cpW_HLoXZnsGVCxiR-aJdERnsT2yPP6Myvt3ygUcWNZ)

#### THEOREM 4.4
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;E_{DFA}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;E_{DFA}" title="\large E_{DFA}" /></a> is a decidable language.

#### PROOF
- A DFA accepts some string iff reaching an accept state from the start state by travelling along the arrows of the DFA is possible.
- To test this condition we can design a TM *T* that uses a marking algorithm similar to that used in Example 2.32.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Yn9aJOkFGcjE_bKbi7MXCsV0ytyoUz9dnJX1qfU_sosGAkFxmQkdjhYfNpi-bbnTyXesCE5E9grO)

#### THEOREM 4.5
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;EQ_{DFA}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;EQ_{DFA}" title="\large EQ_{DFA}" /></a> is a decidable language.

#### PROOF IDEA
- To prove this theorem we use Theorem 4.4.
- We `construct a new DFA C from A and B`, where C accepts **only** those strings that are accepted by `either A or B` but `not both`.
- We can construct C from A and B with the constructions for proving the class of regular languages closed under complementation, union, and intersection.
- Thus, if A and B recognize the same language, C will accept nothing.
- This expression is sometimes called the ***symmetric difference*** of L(A) and L(B).
\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/jMyiaCidSSuY-CjEcnrhPkw0FbyA0xf6tIbRpwNqtFVdsJiSFTb73W5bpAB5awMAn1JtWlV9sOvq)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/PHzBC43vPyRDIv4ZiEmQLuk9gwNDc4yBAiltWmoV_bv-Sk-phLdWYJrYib2tbqXITYut8RztbIa3)
### DECIDABLE PROBLEMS CONCERNING CONTEXT FREE LANGUAGES
 - Generating problem for context free grammars:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/qSeYNJXee90Oq9Po3iYPI0PsK9YoyvO_bUsZX5dskKdjBuFo9-2phVR9u5ZSplXO51gfgYm_wsvy)
 - Emptiness testing problem for context free grammars:\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/kYa_TMktcMGQ42RglU1tsGGy1CXNO-2qZuLZJYkZ208zeUnI_ptiOciAbs853qhLOZ7qV-aOOdST)

 - Similarity of context free grammars languages problem:
   - Because <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;E_{CFG}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;E_{CFG}" title="\large E_{CFG}" /></a> is decidable, you might think we can use a similar strategy to prove that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;EQ_{CFG}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;EQ_{CFG}" title="\large EQ_{CFG}" /></a> is decidable.
   - However, the class of context free grammars is ***not*** closed under intersection or complementation.
   - In fact, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;EQ_{CFG}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;EQ_{CFG}" title="\large EQ_{CFG}" /></a> is not decidable.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/UnznwClHtmlvBLblGvgdtIoXOkg6xzCkCrxKrOL1JYGrdiwM6BAxmLy8tn3OwrbZDXNxxs4yW3US)

#### THEOREM 4.7
 - <a href="https://www.codecogs.com/eqnedit.php?latex=A_{CFG}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A_{CFG}" title="A_{CFG}" /></a> is a decidable language.
#### PROOF IDEA
 - For CFG *G* we want to determine whether *G* generates *w*.
 - One idea is to go through all derivations to determine whether any is a derivation of *w*.
 - This idea ***doesn't work***, as ***infinitely many derivations*** can may have to be tried.
 - If *G* does not generate *w*, this algorithm ***would never halt***.
 - This idea gives a Turing machine that is a recognizer, but not a decider for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{CFG}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{CFG}" title="\large A_{CFG}" /></a>.
 - To make this Turing machine a decider we need to make sure that the algorithm tries only ***finitely many derivations***.
 - In Problem 2.26 we showed that, if *G* were in Chomsky normal form, any derivation of *w* has *2n-1* steps, where *n* is the length of *w*.
 - Everything we say about decidability of problems concerning CFGs applies equally on PDAs.

#### PROOF 
![enter image description here](https://lh3.googleusercontent.com/eb7Ft_eIPDzASzX_GwRF0cdiImtziz1RLMa-ncHy3GA8W5XUI2F4yUbzO4l5NDmzuRx6FgAvcGAv)

### THEOREM 4.8
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;E_{CFG}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;E_{CFG}" title="\large E_{CFG}" /></a> is decidable.

### PROOF IDEA
- To find an algorithm for this problem we might attempt to use TM *S* from Theorem 4.7.
- It states that we can test whether a CFG generates some particular string *w*.
- To determine whether <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L(G)&space;=&space;\phi" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L(G)&space;=&space;\phi" title="\large L(G) = \phi" /></a> the algorithm may try going through all possible *w*'s, one by one.
- But there are infinitely many *w*'s to try, so this method could end up **running forever**.\
&nbsp;
 - In order to determine whether the language of a grammar is empty, we need to test whether the `start variable` can generate a `string of terminals`.
 - The algorithm does so by solving a more general problem.
 - It determines ***for each variable*** whether that variable is **capable of generating a string of terminals**.
 - When the algorithm has determined that a variable can generate a string of terminals, the algorithm keeps track of this information by **`placing a mark on that variable`**.\
 &nbsp;
1. First, the algorithm marks all the terminal symbols.
2. Then, it scans all the rules of the grammar.
3. If it ever finds a rule that permits some some variable to be replaced by some string of symbols all of which are already marked, the algorithm knows that this variable can be marked, too.
4. The algorithm continues until it cannot mark any additional variables.

### PROOF
![enter image description here](https://lh3.googleusercontent.com/ZS1tUMxnVDjdnrPuwsgvh4sxK3hANvyob3d0lyskDXFMHOXTkZsTp_UhAEaR3YkrJbDy6GZv6ndJ)

### THEOREM 4.9
 - Every context free language is decidable.

### PROOF
![enter image description here](https://lh3.googleusercontent.com/cPKfPXxQswx0C1cKkc_asZspw2gAICmO8MpNsjusJpDO6xCcCiwbHlBKUKp0f_3Tc72DJa4cWKnO)

![enter image description here](https://lh3.googleusercontent.com/JR0wc5_ECrn3UEZwg0u5T2El2g2N1FS-ankyGdwS2LbrUsAXaUjDubOVvE54UgmcV--wKD4IOEoz)
## 4.2 The Halting Problem
> In one type of unsolvable problem, you are given a `computer program` and a `precise specification` of what the program is supposed to do.

> You need to verify that the program performs as specified (i.e., that it is correct).

> Because both the program and the specification are mathematically precise objects, you hope to automate the process of verification by feeding these objects into a suitably programmed computer.

> The general problem of software verification is not solvable by computer.

 - *Acceptance problem for a Turing Machine*:
   - Testing whether a particular Turing machine accepts a given string can be describes a language <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{TM}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{TM}" title="\large A_{TM}" /></a>.
   - The language contains all encodings of all Turing machines together with all strings that they accept.
   
![enter image description here](https://lh3.googleusercontent.com/5OrR1yFxG6GRWkTi1GgyGHwT8-vTsETvOFIwQvlJy01zu14Mx2iruede0U-tZPgHJmtbgUITmzSg)

#### THEOREM 4.11
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{TM}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{TM}" title="\large A_{TM}" /></a> is undecidable.
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{TM}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{TM}" title="\large A_{TM}" /></a> is, however, Turing-recognizable.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/F75ZW7GV5lK0R8DbFo4vg8oV3dP8L3jN2LzCyRQfDTrl9EaOjTqOnL6olh1zOSvC8NU0PTO8Eaja)\
&nbsp;
 - Note that this machine loops on input <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;<M,w>" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;<M,w>" title="\large <M,w>" /></a> if *M* loops on *w*, which is why the machine does not decide <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{TM}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{TM}" title="\large A_{TM}" /></a>.
 - Hence <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{TM}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{TM}" title="\large A_{TM}" /></a> is often called the **halting problem**.\
 &nbsp;
  - The Turing machine `U` is an example of *universal Turing machine* first proposed by Turing.
  - This machine is called universal because it is capable of simulating any other Turing machine from the description of that machine.

#### PROOF
- We assume that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{TM}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{TM}" title="\large A_{TM}" /></a> is decidable and obtain a contradiction.
- Suppose that *H* is a decider for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_{TM}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_{TM}" title="\large A_{TM}" /></a>.
- On input <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;<M,&space;w>" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;<M,&space;w>" title="\large <M, w>" /></a>, where *M* is a TM and w is a string, 
   - *H* halts and accepts if *M* halts and accepts.
   - *H* halts and rejects if *M* fails to accept *w*.
 - Now we construct a new Turing machine *D* with *H* as its subroutine.
 - This new TM calls *H* to determine what *M* does when the input to M is its own description \<M>.   
![enter image description here](https://lh3.googleusercontent.com/WAWwl11AY9_g2AF_VjLbHqDznGXzU35bD6p4su7TmbORKImFMvB8jshYlOuzusWwa8rCRUD9Xapz)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/BnCiZBW8o2WWhucoV0tZ9D4BBo8AeEkFjqP5miLJNg8Nnkai7y8KoVVBZL4F2fEv8SMGvGJjtC1W)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/nDt5hkLofWTo873gzdaGVxKPsQbcEGeqJ1sYK_0gDa3Emt_ctHJ6kaRsckHlDpvAU70822cC9LQf)

> What happens when we run *D* with its own description \<D> as input?

![enter image description here](https://lh3.googleusercontent.com/ARPrjW4jkjaSQyCBS188QsHa_iwKfNLgqkWLl8TIFVdCZ3D-B0JiDZgBHEU6uUEqPyMo58jZXuwC)\
&nbsp;
 - No matter what *D* does it id forced to do the opposite, which is obviously a contradiction. Thus neither TM *D* nor TM *H* can exist.
## A TURING UNRECOGNIZABLE LANGUAGE 
> The following theorem shows that, if both a language and its complement are Turing recognizable, the language is decidable.

> Hence, for any undecidable language, either `(1) it` or `(2) its complement` is `not Turing recognizable`.

> We say that a language is `co-Turing recognizable` if it is the complement of a Turing-recognizable language.

#### THEOREM
- A language is decidable iff it is Turing recognizable and co-Turing recognizable.
#### PROOF
- We have two directions to prove --> 
  - First, if A is decidable, we can easily see that both <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A" title="\large A" /></a> and its complement <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\bar{A}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\bar{A}" title="\large \bar{A}" /></a> are Turing-recognizable.
  - Any decidable language is Turing recognizable.
  - The complement of a decidable language is also decidable.\
 &nbsp;
  - For the other direction, if both <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A" title="\large A" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\bar{A}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\bar{A}" title="\large \bar{A}" /></a> are Turing-recognizable, we let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> be the recognizer for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A" title="\large A" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_2" title="\large M_2" /></a> be the recognizer for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\bar{A}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\bar{A}" title="\large \bar{A}" /></a>.
  - The following Turing machine *M* is a decider for A.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/Dzz0N7geLDpHaufcyoGWkMozqKdmyRvw7ZCq7jCGXs0o5fvmcJG2Dqv6hOwQIo-qd_Mu8Em7D6xM)
  - Running the two machines in parallel means that *M* has two tapes, one for simulating <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> and the other for simulating <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_2" title="\large M_2" /></a>.
  - In this case *M* takes turns simulating one step of each machine, which continues until one of them accepts.
  - Every string w is either in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A" title="\large A" /></a> or <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\bar{A}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\bar{A}" title="\large \bar{A}" /></a>.
  - Therefore, either <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> or <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_2" title="\large M_2" /></a> must accept w.
  - Because M halts whenever <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_1" title="\large M_1" /></a> or <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M_2" title="\large M_2" /></a> accepts, *M* always halts and so is a decider.
  - Furthermore, it accepts all strings in A and rejects all strings not in A.
  - so *M* is a decider for *A*, and thus *A* is decidable.