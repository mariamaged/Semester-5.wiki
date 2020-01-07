# First Order Predicate Logic
 - A limitation of propositional logic is the impossibility to express general statements concerning similar cases.
### Language
 - ***Predicate symbols,*** usually denoted by `uppercase letters`. 
   - Each predicate symbol has associated a natural number *n*, n>=0, indicating the number of `arguments` the predicate symbol has.
   - The predicate symbol is called an *n-place* predicate symbol. 
   - 0-place or **nullary** predicate symbols are called (atomic) propositions.
   - One-place, two-place, three-place predicate symbols are also called **unary**, **binary** and **ternary** predicate symbols, respectively.
- ***Variables,*** usually denoted by `lowercase letters` from the end of the alphabet, such as x, y and z, possibly indexed with a natural number.
- ***Function symbols,*** usually denoted by `lowercase letters`, halfway the alphabet.
    - Each function symbol has associated a natural number *n*, n>=0, indicating its number of `arguments`.
    - The function symbol is *n-place*.
    - Nullary function symbols are usually called constants.
 - The *logical connectives* which have already been discussed.
 - Two *quantifiers*: the *universal quantifier* <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\forall" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\forall" title="\large \forall" /></a>, and the existential quantifier <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\exists" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\exists" title="\large \exists" /></a>.
    - The quantifiers should be read as follows: if x is a variable, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\forall&space;x" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\forall&space;x" title="\large \forall x" /></a> means `'for each' x`  or `'for all' x`, and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\exists&space;x" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\exists&space;x" title="\large \exists x" /></a> means `'there exists an x'`.
- A number of *auxiliary symbols* such as `parentheses` and `commas`.

## Definitions
 - A **term** is defined as follows:
    - **(1)** A constant is a term.
    - **(2)** A variable is a term.
    - **(3)** If *f* is an n-place function symbol, n>=1 and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t_1,....t_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t_1,....t_n" title="\large t_1,....t_n" /></a> are terms, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f(t_1,....,f_t)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;f(t_1,....,f_t)" title="\large f(t_1,....,f_t)" /></a> is a term.
    - **(4)** Nothing else is a term.\
 &nbsp;
 - An atomic formula, or `atom` for short is an expression of the form <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P(t_1,....,t_n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P(t_1,....,t_n)" title="\large P(t_1,....,t_n)" /></a>, where P is an *n-place predicate symbol*, n>=0 and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t_1,&space;....,&space;t_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t_1,&space;....,&space;t_n" title="\large t_1, ...., t_n" /></a> are terms.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/HNBmQ64xfkmUjTN6-7SmaTDTtASy6bcSwJ-E_0G7YSTYHllqCKlvLyR-XKTVqDoK_T5FMCISEodm)\
&nbsp;
 - Composite formulas can be formed using the logical connectives given in Section 2.1, together with the two quantifiers <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\forall" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\forall" title="\large \forall" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\exists" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\exists" title="\large \exists" /></a> just introduced.\
&nbsp;
 - A well formed formula in ***predicate logic***, and the set of `free variables <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\exists" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\exists" title="\large \exists" /></a>of a well-formed formula are defined as follows:\
&nbp;
 - **(1)** An atom is a well-formed formula. The set of free variables of an atomic formula consists of all the variables occurring in the terms in the atom.
 - **(2)** Let F be a well-formed formula with an associated set of free variables. Then, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(\neg&space;F)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(\neg&space;F)" title="\large (\neg F)" /></a> is a well-formed formula. The set of free variables of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(\neg&space;F)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(\neg&space;F)" title="\large (\neg F)" /></a> equals the set of free variables of *F*.
 - **(3)** Let F be a well-formed formula with an associated set of free variables. Then, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(F&space;\wedge&space;G),&space;(F&space;\vee&space;G),&space;(F&space;\rightarrow&space;G),&space;(F&space;\longleftrightarrow&space;G)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(F&space;\wedge&space;G),&space;(F&space;\vee&space;G),&space;(F&space;\rightarrow&space;G),&space;(F&space;\longleftrightarrow&space;G)" title="\large (F \wedge G), (F \vee G), (F \rightarrow G), (F \longleftrightarrow G)" /></a> are well-formed formula. The set of free variables of these last mentioned formulas is equal to the union of the sets of free variables of F and G.
 - **(4)** If F is a well-formed formula and x is an **element** of the **set of free variables**, then both <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\forall&space;x&space;F" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\forall&space;x&space;F" title="\large \forall x F" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\exists&space;F" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\exists&space;F" title="\large \exists F" /></a> are well-formed formulas. The set of free variables of each of these formulas is equal to the set of free variables of *F* from which the variable x has been removed. 
   - The variable x is called bound by the quantifier <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\forall" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\forall" title="\large \forall" /></a> or <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\exists" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\exists" title="\large \exists" /></a>.
 - Nothing else is a well-formed formula.\
&nbsp;
 - Parentheses will be omitted from well-formed formulas as long as **ambiguity cannot occur**.
 - The quantifier has a higher than the connectives.\
 &nbsp;
  - A well-formed formula is called a **sentence** or a **closed formula** if its free variables is an empty set.
    - Otherwise, it is called an **open formula**.
    - The term **formula** will be used to mean a **closed formula**.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/kcMBjEAMXMBS6_7nnJm11fAaPaWh2KGRrJ6PWZ5qjOP4Wv2y9yxyz_XX2CULfyrJsPNTXixAFjhd)

#### Quantifiers Scope
![enter image description here](https://lh3.googleusercontent.com/vL3TTmVglauvEjK0dfSPaK8eEpTtxjHrrDK2_1bdCkFaXUQ2xDH9q1LlMZOSlx6TU-nWQ-8rxGw5)
#### Assigning Values
 - In propositional logic, the truth value of a formula under a given interpretation is obtained by assigning either the truth value *true* or *false* to each of its constituent atoms according to this specific interpretation.\
 &nbps;
  - In predicate logic, a structure representing the reality is associated with the *meaningless set* of symbolic formulas: in a **structure** the **objects** or **elements** of the domain of discourse, or **domain** for short, are enlisted, together with functions and relations defined on the domain.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/1BoRFL549V7Yak6tE_jnQOJiVCdzqqFmW-fJMUDDOlkXfbnpfQ_eA8xkyEUsYitow14texlUfRLt)

#### Example
 - Consider the formula A(c).
 - We associate the predicate having the intended meaning **'is a car'** with the predicate symbol A.
 - The formula should be *true* if the constant representing a Buggati is associated with c.
 - On the other hand, the same formula should be *false* if the constant representing a volvo truck is associated with the constant c.
 - However, if we associate the predicate **'Truck'** with A, the truth values of A(c) for the two constants should be opposite to the ones mentioned before.

### Assignment
 - An assignment (valuation) v to a set of formulas *F* in a given structure *S* with domain *D* is a mapping from the set of variables in *F* to *D*.
 - The interpretation of (terms and) functions in a structure *S* under an assignment *v* now consists of the following steps:
    1. **First,** the constants in the formulas are assigned elements from *D*.
    2. **Secondly,** the variables are replaced by the particular elements from *D* that have been assigned to them by *v*.
    3. **Then**, the predicates and functions symbols occurring in the formulas are assigned predicates and functions from *S*.
    4. Finally, the truth values of the formulas are determined.

#### Example
 - The open formula:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/n1xMaaf6VmOnZl6PArECdP8Czo6yLvYBf3wiu_vgJtLQy0zkYUsUvN7xJAdYiWkXJaeq43a0Q9LO)\
contains the unary predicate symbols *A* and *O*, and the free variable *x*.
 - Consider the structure S consisting of the domain <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;D&space;=&space;\{buggati,volvo-truck,alpha-romeo\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;D&space;=&space;\{buggati,volvo-truck,alpha-romeo\}" title="\large D = \{buggati,volvo-truck,alpha-romeo\}" /></a>.
 - And the **set of predicates containing the comprising of the following elements:**
   - A `unary` predicate *Car*, with intended meaning 'is a car', defined by Car(buggati) = true, Car(alfa-romeo) = true and Car(volvo-truck) = false.
   - A `unary` predicate *FourWheels* with the intended meaning 'has four weels', defined by FourWheels(buggati) = false, FourWheels(volvo-truck)  = false, FourWheels(alfa-romeo) = true.
 - Consider the closed formula:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/w5YsSByAFiNJAWp4QtOKX0bD4IxuXCub9ZwsHOVN4llXOk9Px5Y1-vlZpjEDUvhiFHum1ryXVm-X)
 - It is obvious that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F'" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F'" title="\large F'" /></a> is false because in the case of buggati, True implies False is equivalent to false. Hence, x is not a free variable. Each x in the D should make the implication true.
 - The notions **valid**, **invalid**, **satisfiable**, **unsatisfiable**, **logical consequence** and **equivalence** have meaning in predicate logic similar to their meanings in propositional logic.
 - In addition to equivalences, predicate logic also has some laws of equivalence for quantifiers.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/fbVyurVq0uTcpeU5GDCJ7ojWuSeHamtVIKEZLa_wCMVJ3NoXIBmOOeyVMPa2Nful8oVhnZ_3MIOH)

#### Example A.14
 - We take the unary (meaningless) predicate symbols *C*, *F*, *V*, *W*, *E*.
 - We take the constants *a*, *b*.
 - Consider the `structure` *S* in the `reality` with a `domain` containing of the **alpha-romeo** and **buggati**, which are assigned to the constants a and b respectively.
 - The set of predicates in *S* comprises the unary predicates: *Car*, *Fast*, *Vehicle*, *FourWheels*, and *Exception*, which are taken for the predicate symbols *C*, *F*, *V*, *W*, *E*, respectively.
 - The structure S and the mentioned interpretation have been carefully chosen so as to satisfy the above-given closed formulas, for instance by giving the following intended meaning to the predicates:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/-oDBEK9kAW6WAhCjKLhpgRQzzWykrF2kYfPRBb3FVEES-glmJWkZTML-8zEZFS30ZTK7M2IXqAMX)
#### Formulas
 - **(1)** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\forall&space;x(C(x)&space;\rightarrow&space;V(x))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\forall&space;x(C(x)&space;\rightarrow&space;V(x))" title="\large \forall x(C(x) \rightarrow V(x))" /></a>.
   - Meaning: Expresses the knowledge that every car is a vehicle.
 - **(2)** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F(a)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F(a)" title="\large F(a)" /></a>
    - Meaning: Expresses the knowledge that alpha-romeo is Fast.
 - **(3)** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\forall&space;x(F(x)&space;\rightarrow&space;C(x))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\forall&space;x(F(x)&space;\rightarrow&space;C(x))" title="\large \forall x(F(x) \rightarrow C(x))" /></a>
   - Meaning: Expresses the knowledge that every fast car is a car.
  - **(4)** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\neg&space;E(a)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\neg&space;E(a)" title="\large \neg E(a)" /></a>
     - Meaning: Expresses the knowledge that alfa-romeo is not an exception to the rule that cars have four wheels which has formalized in logic in formula 5.
 - **(5)** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\forall&space;x(C(x)&space;\wedge&space;\neg&space;E(x)&space;\rightarrow&space;W(x))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\forall&space;x(C(x)&space;\wedge&space;\neg&space;E(x)&space;\rightarrow&space;W(x))" title="\large \forall x(C(x) \wedge \neg E(x) \rightarrow W(x))" /></a>
    -  Meaning: Expresses the knowledge that each car which is not an exception has four wheels.
  - **(6)** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F(b)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F(b)" title="\large F(b)" /></a>
    - Meaning: Expresses the knowledge that bugatti is a fast car.
  - **(7)** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\neg&space;W(b)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\neg&space;W(b)" title="\large \neg W(b)" /></a>
     - Expresses the knowledge that bugatti doesn't have four wheels.
 - **(8)** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;E(b)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;E(b)" title="\large E(b)" /></a>
   - Meaning: Expresses that buggati is an exception to the rule that cars have four wheels.  

## A.3 Clausal Form of logic
 - **Definition A.13**: A literal is an atom, called a positive literal, or a negation of an atom called a negative literal.
 - **Definition 1.14**: A clause is a closed formula of the form\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/0FHzrsk2t9SGZkN-u5tlSwECOuAdZ6BHpaU_qkEoEqLvtSKR2rLqzzbdzPVfAiMJgoRcKKBlr385)\
where each <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L_i" title="\large L_i" /></a>, i = 1,...,m, m>=0, is a `literal`, with <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L_i&space;\neq&space;L_j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L_i&space;\neq&space;L_j" title="\large L_i \neq L_j" /></a> for each <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;i&space;\neq&space;j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;i&space;\neq&space;j" title="\large i \neq j" /></a>, and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x_1,...,x_s" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x_1,...,x_s" title="\large x_1,...,x_s" /></a>, s>=0, are variables occurring in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;L_1&space;\vee&space;...&space;\vee&space;L_m" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;L_1&space;\vee&space;...&space;\vee&space;L_m" title="\large L_1 \vee ... \vee L_m" /></a>.\
&nbsp;
 - If m = 0, the clause is said to be the empty clause, denoted by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\square" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\square" title="\large \square" /></a>.
 - The empty clause is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\square" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\square" title="\large \square" /></a> is interpreted as a formula which is always *false*.
 - In other words, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\square" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\square" title="\large \square" /></a> is an unsatisfiable formula.\
&nbsp;
 - **Definition A.15** A formula F is in prenex normal form if *F* is of the form\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Ma_a2VjiKP80SHlOJ6Q3g3GFWBUeHEkQqI5jKWE5xDk8QqICt6PRv6wexjvElDq1qYmbCUO90apO)\
where each <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;Q_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;Q_i" title="\large Q_i" /></a>, i = 1,...,n, n>=1 equals one of the quantifiers <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\forall&space;$&space;or&space;$&space;\exists" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\forall&space;$&space;or&space;$&space;\exists" title="\large \forall $ or $ \exists" /></a>, and where M is a formula in which no formula occurs.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;Q_1x_1...Q_nx_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;Q_1x_1...Q_nx_n" title="\large Q_1x_1...Q_nx_n" /></a> is called the prefix.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M" title="\large M" /></a> is called the **matrix**.\
&nbsp;
 - A formula F in prenex normal form is in conjuctive normal form if the matrix of *F* is of the form\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/pbr_L0R2QGpq4LNAD3lrOeMpQKCDZ3MviBXFj47veF0PY9zTkdCNBVWDIB-M8Btun3vkn461Yhce)\
&nbsp;
 - Where each <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F_i" title="\large F_i" /></a>, i = 1,...n, i>=1, is a disjunction of literals.


### Example
![enter image description here](https://lh3.googleusercontent.com/yvnLqrSlYwijTuXOTNA3YTYmmyQ4vPJDNQKWoCQ_NQFGmq04A4pghYv2NFqOOdRZCK5AsvIp0Sbb)

 - First formula --> is **not in prenex normal form**.
 - Second formula --> is **in prenex normal form**.
 - Third formula --> is **in prenex normal form and conjunctive normal form**.

### Conversion Steps to Conjunctive Normal Form
 - Consider the following formula:\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/68NeKu5JYBo1BA3bmJCAJcxS0Fulr53kNwl8d2nhT-K5lmXCQXnphOTNmBuVQNZ9kF8oQ6tPtZN-)

#### Step 1
 - Eliminate all implication symbols using the equivalences <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F&space;\rightarrow&space;G&space;\equiv&space;\neg&space;F&space;\vee&space;G" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F&space;\rightarrow&space;G&space;\equiv&space;\neg&space;F&space;\vee&space;G" title="\large F \rightarrow G \equiv \neg F \vee G" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\neg&space;(\neg&space;F)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\neg&space;(\neg&space;F)" title="\large \neg (\neg F)" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/dI9x3O-mLTv7KIOvjfGdL4_epLyo1VwZPc_FjMwxVr_QUiHJ7MvkRt4NXDg_1rbpIgS7p7o3szya)
 - If a formula contains bi-implication symbols, these can be removed by applying the equivalences <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F&space;\longleftrightarrow&space;G&space;\equiv&space;(F&space;\rightarrow&space;G)&space;\wedge&space;(G&space;\rightarrow&space;F)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F&space;\longleftrightarrow&space;G&space;\equiv&space;(F&space;\rightarrow&space;G)&space;\wedge&space;(G&space;\rightarrow&space;F)" title="\large F \longleftrightarrow G \equiv (F \rightarrow G) \wedge (G \rightarrow F)" /></a>.

#### Step 2
 - Diminish the scope of the negation symbols in such a way that each negation symbol **only governs a single atom**.
 - This can be done by using the equivalences:
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\neg&space;\forall&space;x&space;F(x)&space;\equiv&space;\exists&space;x&space;\neg&space;F(x)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\neg&space;\forall&space;x&space;F(x)&space;\equiv&space;\exists&space;x&space;\neg&space;F(x)" title="\large \neg \forall x F(x) \equiv \exists x \neg F(x)" /></a>.
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\neg&space;\exists&space;x&space;F(x)&space;\equiv&space;\forall&space;x&space;\neg&space;F(x)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\neg&space;\exists&space;x&space;F(x)&space;\equiv&space;\forall&space;x&space;\neg&space;F(x)" title="\large \neg \exists x F(x) \equiv \forall x \neg F(x)" /></a>.
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\neg(\neg&space;F)&space;\equiv&space;F" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\neg(\neg&space;F)&space;\equiv&space;F" title="\large \neg(\neg F) \equiv F" /></a>.
    - Laws of DeMorgan's.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/tKnb6NIN-m9-zdf59wZAZhONbx2BvEI0FDRVeQyJKBE6ejZGqh6Mk_G6SXXtbWUmpIDDDYgLddt-)

#### Step 3 
  - Formulas only differing in the names of their bound variables are called **variables**.
 - Rename the variables in the formula using the equivalences <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\forall&space;x&space;F(x)&space;\equiv&space;\forall&space;y&space;F(y)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\forall&space;x&space;F(x)&space;\equiv&space;\forall&space;y&space;F(y)" title="\large \forall x F(x) \equiv \forall y F(y)" /></a>, so that each quantifier has its own uniquely named variable:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/p6Vx0xNNsEdiOXdS0Eom8ertPP4YHLPN5PCK-SKQLIRZW7C_HTggZyQQvvHAUCvr4hxUKr-YDa-w)

#### Step 4 
- Eliminate all `existential quantifiers`.
- For any existentially quantifiable variable *x* `not lying within the scope of a universal quantifier`, all occurrences of *x* in the formula within the scope of existential quantifier can be replaced by a new, that is, **not previously used symbol**,` constant symbol` *c*.
- The particular existential quantifier may then be removed.
- For instance, the elimination of the existential quantifier in the formula <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\exists&space;x&space;P(x)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\exists&space;x&space;P(x)" title="\large \exists x P(x)" /></a> yields a formula <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P(c)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P(c)" title="\large P(c)" /></a>.\
&nbsp;
 - However, if an existentially quantified variable x *y* `lies within the scope of one or more universal quantifiers` with the variables <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x_1,...,x_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x_1,...,x_n" title="\large x_1,...,x_n" /></a>, n>=1, then the variable y **may be functionally dependent** upon <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x_1,...,x_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x_1,...,x_n" title="\large x_1,...,x_n" /></a>.
 - Let this dependency be represented explicitly by means of a new *n*-place function symbol *g* such that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;g(x_1,..,x_n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;g(x_1,..,x_n)" title="\large g(x_1,..,x_n)" /></a> = y.
 - These functions are called **Skolem functions**.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/-zKEmZFYDl5O5jxtwE7lenVchawGmtUU_Osbsbv4gV7qYhDjZUBLzPEweQs_R1Fg7jT5Q5UeMFZd)

#### Step 5
 - Transform the formula into prenex normal form, by placing all the universal quantifiers in front of the formula:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/91zU3f_zJEUhdSEye2G55ZzkDNs1UvwUQiipw6pOSPvlwbuDzZB-yijInwFXpmuTTnZJ5VkPh4MR)
 - **Note:** this is allowed because each quantifier applies to a uniquely named variable; this means that the scope of all quantifiers s  the entire formula.

#### Step 6
 - Bring the matrix in conjunctive normal form using the distributive laws;\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/GS8Gy9Kfzj-ztwP2EYJyU5Ws7_FFJHdvK-QwSDTe-P4VMaPfXSZJ6e3-5P91J5gbTWN6qhyospzH)
#### Step 7
 - Select the matrix by disregarding the prefix:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/VLC0Zl2djks2grFUEgBEdomAcjeys2h17dTvIcXWC5ukg46QEEb12oU4r4wCctfOovsOrNzIOSCZ)

> **All variables in the matrix are now implicitly considered to be universally quantified.**

#### Step 8
 - Translate the matrix into a set of of clauses, by replacing the formulas of the form <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F&space;\wedge&space;G" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F&space;\wedge&space;G" title="\large F \wedge G" /></a> by a set of clauses.