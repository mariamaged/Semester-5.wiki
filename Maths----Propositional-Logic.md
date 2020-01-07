# Logic And Resolution
> One of the earliest formalisms for the representation of knowledge is ***logic***.
 - The formalism is characterized by a well-defined **syntax** and **semantics**, and provides a number of `inference rule` to `manipulate logic formulas` on the `basis of their form` in order to `derive new knowledge`.

## Propositional Logic
 - Propositional logic may be viewed as a `representation language` which allows us to `express` and `reason` with `statements` that are ***either true or false***. 
 - Examples of such statements are:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Ufz6_UpWwFJzqC46QkODgZsmEniNKhDXmiZvFMxl1PuhIpcNcsg080Oj4vNvkbxIkffLjIlKfxXJ)\
&nbsp;
 - Statements like this are called **propositions** and are usually denoted in propositional logic by **uppercase letters**.
 - Simple propositions such as *P* and *Q* are called **atoms**.
 - Atoms can be combined with so-called `logical connectives` to yield **composite propositions**.
 - In the language of propositional logic, we have the following five connectives at our disposal:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/FIc3U6_9gJ3tyT7Bx9eQ-MLGknUC6ctUjuytQ98oYfy9t3WMLUXseCfiQsHOjQ2tevsmjfaalQh7)
 - For example, when we assume that that the propositions *G* and *D* have the following meaning:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/4_1-Em11Ca9BVWk6E9jhzwRef5CL5xo-wbHUDZo_pdjhJJFXSJbld8DNJa_ajl0mYMHrdXDE39tY)\
Then, the composite proposition\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Xp7W2gdJiZVxGQQlQ5MXn0VjfazIeU7IUW9fxfNLaPCrM15ZumCLsU2vjXBEoqT5sHaTxPX6YecR)\
has the meaning "A Bugatti is a car AND a Bugatti has 5 wheels".

#### Definition A.1
> *A well-formed formula in propositional logic an expression having one of the following forms:*
 - **(1)** *An atom is a well-formed formula*.
 - **(2)** *If *F* is a well-formed formula, then (<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\neg&space;F" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\neg&space;F" title="\large \neg F" /></a>) is a well-formed formula*. 
 - **(3)** *If F and G are well-formed formulas, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F&space;\wedge&space;G" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F&space;\wedge&space;G" title="\large F \wedge G" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F&space;\vee&space;G" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F&space;\vee&space;G" title="\large F \vee G" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F&space;\rightarrow&space;G" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F&space;\rightarrow&space;G" title="\large F \rightarrow G" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F&space;\longleftrightarrow&space;G" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F&space;\longleftrightarrow&space;G" title="\large F \longleftrightarrow G" /></a> are well-formed formulas.*
 - **(4)** No other formula is a well-formed.\
&nbsp;
 - In the following, the term `formula` is used instead as an abbreviation when a `well-formed formula` is meant.
 - In well-formed formula, parentheses may be omitted as long as no amiguity can occur.
 - The adopted priority of the connectives is, in ***in decreasing order***:\
 &nbsp;
 <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\neg&space;\wedge&space;\vee&space;\rightarrow&space;\longleftrightarrow" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;\neg&space;\wedge&space;\vee&space;\rightarrow&space;\longleftrightarrow" title="\large \neg \wedge \vee \rightarrow \longleftrightarrow" /></a>\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/OSps4LLkVhWLSEcWKQ-YQ5pY7ak7a4Y3MImpNIa-HLwN7yBa_oRYchI7_Wsp378pIZJFRAdp3wN7)
#### Semantics
 - The `truth` or `falsity` of a formula is called its ***truth value***.
 - The meaning of a formula in propositional formula is defined by means of a function <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w:&space;PROP&space;->&space;{true,&space;false}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w:&space;PROP&space;->&space;{true,&space;false}" title="\large w: PROP -> {true, false}" /></a>, which assigns to each proposition in the set of propositions either the truth value *true* or *false*.
    - Consequently, the information that the atom *P* has the truth value *`true`*, is now denoted by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w(P)&space;=&space;true" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w(P)&space;=&space;true" title="\large w(P) = true" /></a>.
    - The information that the atom P has the truth value *`false`* is denoted by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w(P)&space;=&space;false" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w(P)&space;=&space;false" title="\large w(P) = false" /></a>.
    - Such a function *w* is called an **interpretation function**.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/00D1a_MuIdd33CQU4LaVXONiS-6OUR2TbkHAnw67O3dJ3kftnCc8VSgYgz34MS0vBidLZzpnTTto)\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/AZDkMB652MqJTz9iMvgBDDtL7Uv10CHSH3E9dXFkrjZAuU3f7a_2xFlAdbAiiq8tF_j2Qlz52a53)\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/c0gKeMFE7vPQ1z2hIogR42sTSrXChthlfZqB5TEUuuUKZ0AFksXYc1dYhF7Ynckwb2dLFgiiRlL4)
 - If *w* is an interpretation which assigns to a given formula *F* the truth value *true*, then *w* is called a **model** of *F*.
 - In a formula containing *n* `different atoms`, there are <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^n" title="\large 2^n" /></a> different ways of assigning truth values to the atoms in the formula.

#### More Definitions
 - A *formula* is called a **valid** *formula* if its true under all interpretations.
    - A valid formula is often called a **tautology**.
    - A *formula* is called **invalid** if it is not valid.
    - So, a valid formula is true regardless of the truth or falsity of its constituent atoms.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P&space;\rightarrow&space;(\neg&space;Q&space;\wedge&space;R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P&space;\rightarrow&space;(\neg&space;Q&space;\wedge&space;R)" title="\large P \rightarrow (\neg Q \wedge R)" /></a> is invalid.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;((P&space;\rightarrow&space;Q)&space;\wedge&space;P)&space;\rightarrow&space;Q" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;((P&space;\rightarrow&space;Q)&space;\wedge&space;P)&space;\rightarrow&space;Q" title="\large ((P \rightarrow Q) \wedge P) \rightarrow Q" /></a> is valid.\
&nbsp;
 - A *formula* is called **unsatisfiable** or **inconsistent** if the formula is false under all interpretations.
    - An unsatisfiable formula is also called a **contradiction**.
    - A formula is called **satisfiable** or **consistent** if it is not unsatisfiable.\
  &nbsp;
   - Note that a formula is valid precisely when its negation is unsatisfiable and vice versa.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/ke4XVf3y4M_UJmNRh2F2Y3_uS0tdvfz8u_rRGW1oqFQE2rFNV78CILzKYqcBaN2e0nYgzyWvWtQP)\
 &nbsp;
  - Two formula *F* and *G* are **equivalent**, written as <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F&space;\equiv&space;G" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F&space;\equiv&space;G" title="\large F \equiv G" /></a>, if the truth values of *F* and *G* are the same under all possible interpretations.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/ke4XVf3y4M_UJmNRh2F2Y3_uS0tdvfz8u_rRGW1oqFQE2rFNV78CILzKYqcBaN2e0nYgzyWvWtQP)

## Laws
 - Using Truth Tables these logical equivalences can easily be proven.
 - These equivalences are called ***laws of equivalence***.
   - Law (a) is called the law of `double negation`.
   - Laws (b) and (c) are called the `commutative laws`.
   - Laws (d) and (e) are called the `associative laws`.
   - Laws (f) and (g) are called the `distributive laws`.
   - Laws (j) and (k) are called as the laws of `De morgan`.
- These laws often are used to transform a given well-known formula into a `logically equivalent` but `syntactically different formula`.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/_ZyB4687PcpO4ciPtV05_KxCRnwlut-YPXVr5nM1hHpKPxdgjhlQ6BozShR0S9omIsi4VBqMS-Jj)

 - In the following, a `conjunction of formulas` is often written as a `set of formulas`, where the `elements of the set` are taken as the `conjunctive subformulas` of the given formula.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/OSXP8YR3M5VgEIXqOlfWmB9C775RV5To2zvddE-0fRuTGSA4Ce1VktnezFMc7VlHZaS72XjP66LV)
 - Truth tables can be applied to determine whether or not a given formula `follows logically` from a given set of formulas.
    - Informally speaking, a formula follows logically from a set if it is satisfied by all interpretations satisfying the given set of formulas; we say the formula is a **logical consequence** of the formulas in the given set.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/S71eW-OAIayKehXfOG7GdDs6iGILe14ywB4JUILqTNMGv2V2zCWOa7c94Cl0yy9JUVAVzNruvMQi)\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/xvnvBxLOSa06Apb9O4H-wlWO_DujdFQxfPEyHQDFFYmcXkWyE8C9ZSORpl__Lc1vpauAIbPrhWAV)

 - Note that another way of stating that two formulas are logically equivalent, that is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F&space;\equiv&space;G" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F&space;\equiv&space;G" title="\large F \equiv G" /></a>, is to say that both <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{F\}&space;\models&space;G" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{F\}&space;\models&space;G" title="\large \{F\} \models G" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{G\}&space;\models&space;F" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{G\}&space;\models&space;F" title="\large \{G\} \models F" /></a>, which can be also expressed as <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\models&space;(G&space;\longleftrightarrow&space;F)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\models&space;(G&space;\longleftrightarrow&space;F)" title="\large \models (G \longleftrightarrow F)" /></a>.

#### Semantics Notes
 - Satisfiabilily, validity, equivalence, logical consequence are ***semantic notations***.
    - These properties are generally established using truth tables.
 - However, for deriving logical consequences from a set of formulas for example, propositional logic provides us other techniques than using truth tables as well.
    - It is possible to derive logical consequences by ***synctatic*** operations only.
    - A formula which is **`derived from a given set of formulas`** then is guaranteed to be a logical consequence of that set if the syntactic operations employed meet certain standards.
    - Systems in which such syntactic operations are defined, are called *(formal) deduction systems*.
    - An example of a deduction system is an *axiomatic system*, consisting of a **(1) formal language**, such as the language of propositional logic described above, **(2) a set of inference rules (the syntactic operations)**, and a **(3) set of axioms**.
# RESOLUTION AND PROPOSITIONAL LOGIC
- Consider a set of formulas *S* in **clausal form**.
- Suppose that we are given a formula *G*, also in **clausal form**, for which we have to prove that it can be derived from *S* by applying resolution.
- Proving <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;\vdash&space;G" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;\vdash&space;G" title="\large S \vdash G" /></a> is equivalent to proving that the set of clauses *W*, consisting of the clauses in *S* supplemented with the **negation of the formula *G***, that is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w&space;=&space;S&space;\cup&space;\{\neg&space;G\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w&space;=&space;S&space;\cup&space;\{\neg&space;G\}" title="\large w = S \cup \{\neg G\}" /></a>, is **unsatisfiable**.
- Resolution on *W* now proceeds as follows:
   - First, it is checked whether or not *W* contains the empty clause <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\square" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\square" title="\large \square" /></a>; if this the case, then *W* is **Unsatisfiable**, and *G* is a logical consequence on *S*.
   - If the empty clause <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\square" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\square" title="\large \square" /></a> is not in *W*, then the resolution is applied on a suitable pair of clauses from *W*, yielding a new clause.
   - Every clause derived in this way is added to *W*, resulting in a set of clauses on which the same resolution procedure is applied.
   - The entire procedure is repeated until some generated set of clauses has been shown to contain the empty set <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\square" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\square" title="\large \square" /></a>, indicating unsatisfiability of *W*, or until all possible new clauses have been derived.

### Example A.20
 - Consider the following set of clauses:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/W3AeSHm-uF218UauQpXYGpNNk3ZnhUfnhCbwvKvK7cUPg-qIAwpLvtB_HFFEM3ghgB34hpI4Eafe)\
&nbsp;
 - These clauses contain ***complementary literals***, that is, literals having opposite logic values, namely <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P" title="\large P" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\neg&space;P" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\neg&space;P" title="\large \neg P" /></a>.
 - Applying resolution, a new clause <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_3" title="\large C_3" /></a> is derived being the **`disjunction`** of the original clauses <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2" title="\large C_2" /></a> in which the complementary literals have been **cancelled out**.
 - So, application of resolution yields the clause\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/oRpayrmw-8UoapOj8lLlrQbPxTLXkyFThFJ-f5hu1A84fXdf1E5qW3v2JnzkOy-9sTOU5f2TmXnt)\
which is then added to the set of clauses.
#### DEFINITION
- *Consider the two clauses <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2" title="\large C_2" /></a>  containing the literals <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L_1" title="\large L_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L_2" title="\large L_2" /></a> respectively, where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L_1" title="\large L_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L_2" title="\large L_2" /></a> are complementary.* The procedure of resolution proceeds as follows:\
&nbsp;
    - **(1)** Delete <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L_1" title="\large L_1" /></a> from <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L_2" title="\large L_2" /></a> from <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2" title="\large C_2" /></a>, yielding the clauses <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1'" title="\large C_1'" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2'" title="\large C_2'" /></a>;
   - **(2)** Form the disjunction <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C'" title="\large C'" /></a> of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1'" title="\large C_1'" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2'" title="\large C_2'" /></a> ;
   - **(3)** Delete (possibly) redundant literals from <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C'" title="\large C'" /></a>, thus obtaining the clause *C*.
- The resulting clause <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C" title="\large C" /></a> is called the **resolvent** of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2" title="\large C_2" /></a>.
- The clauses <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2" title="\large C_2" /></a> are said to be the **parent clauses** of the resolvent.

### Soundness theorem
 - Resolution has the important property that when two given parents clauses are **true** under under a given interpretation, their resolvent is **true** under the same interpretation as well: resolution is a `sound inference rule`.

#### THEOREM A.1 (soundness of resolution)
 - Consider two clauses <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2" title="\large C_2" /></a> containing complementary literals.
 - Then `any` resolvent <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C" title="\large C" /></a> of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{C_1,C_2\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{C_1,C_2\}" title="\large \{C_1,C_2\}" /></a>.
#### PROOF
 - We are given that the two clauses <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2" title="\large C_2" /></a> contain complementary literals.
 - So it is possible to write <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2" title="\large C_2" /></a> as <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1&space;=&space;L&space;\vee&space;C_1'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1&space;=&space;L&space;\vee&space;C_1'" title="\large C_1 = L \vee C_1'" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2&space;=&space;\neg&space;L&space;\vee&space;C_2'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2&space;=&space;\neg&space;L&space;\vee&space;C_2'" title="\large C_2 = \neg L \vee C_2'" /></a> respecively for some literal <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L" title="\large L" /></a>.
 - By definition, a resolvent *C* is equal to <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1'&space;\vee&space;C_2'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1'&space;\vee&space;C_2'" title="\large C_1' \vee C_2'" /></a> from which possibly redundant literals has been removed.
 - Now, suppose that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_2" title="\large C_2" /></a> are both true under the intrepetation **w** as well.
 - We then have to prove that *C* is true under the same interpretation **w** as well.
 - Clearly <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L" title="\large L" /></a> or <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\neg&space;L" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\neg&space;L" title="\large \neg L" /></a> is **false**.
 - Suppose that L is `false` under `w`, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> obviously contains **more than one literal**, since otherwise <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1" title="\large C_1" /></a> would be false under w.
 - It follows that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1'" title="\large C_1'" /></a> is true under `w`.
 - Hence, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C_1'&space;\vee&space;C_2'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C_1'&space;\vee&space;C_2'" title="\large C_1' \vee C_2'" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;C" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;C" title="\large C" /></a>is true under w.

### Completeness Theorem
> Resolution is also a complete inference rule.

#### Example A.21
 - In the definition of a clause in Section 2.3, it is mentioned that a clause was not allowed to contain duplicate literals.
 - This condition appears to be a necessary requirement for the completeness of resolution.
 - For example, consider the following set of formulas:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/3S3Eg1CMWZbrx-5szv1xXTvuDU-x-h2tVN3JeOvMudgfsbCOsrgwVUd7k3RZ8mzq8WZ58ecCByDA)\
&nbsp;
 - It will be evident that *S* is unsatisfiable, since <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P&space;\vee&space;P&space;\equiv&space;P" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P&space;\vee&space;P&space;\equiv&space;P" title="\large P \vee P \equiv P" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\neg&space;P&space;\vee&space;\neg&space;P&space;\equiv&space;\neg&space;P" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\neg&space;P&space;\vee&space;\neg&space;P&space;\equiv&space;\neg&space;P" title="\large \neg P \vee \neg P \equiv \neg P" /></a>.
 - However, if resolution is applied to *S* in every step the tautology <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P&space;\vee&space;\neg&space;P" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P&space;\vee&space;\neg&space;P" title="\large P \vee \neg P" /></a> is derived.
 - It is not possible to derive the empty clause <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\square" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\square" title="\large \square" /></a>.