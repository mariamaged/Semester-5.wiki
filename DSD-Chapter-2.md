#  DSD Chapter 2

##  2.1 Boolean Algebra

###  2.1.1 Values

|First Value| Second Value |
|--|--|
| Logic 1 | Logic 0 |
| ON | OFF |
| TRUE | FALSE |

###  2.1.2 Operators

- In decreasing order of precedence:
- NOT
- AND
- OR
- IMPLIES
- EQUIVALENCE

###  2.1.3 Truth Tables

![enter image description here](https://lh3.googleusercontent.com/0pIU6XRvyA_Y2Ho1kj0k5-tO5wtOdvKv3YeyT2qZJ-jl0QKmWPPLGUTbB9W5xnDqB82MxI7Ly6zg)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/nOPR9voFTmYr76jUkWEZG7xrsbQWiPJrYbmCstHeE9zuVn2xEAD3mUromw_tXObofChh2nWLrSWC)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/TJ_TndpfXdy85N4J6CXjyimtabGIdm6NamfPjtKMT3B3trYrQJz_hR655HfqlTbYeHIfEJ_Mjr7M)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Yodj213lq9zcTy5z7aDOf8eN_-Rp48i7xZgjo_ORIksLjiowfKUZUMYAmqEwn_G7r-A316PgRP_Q)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/pWmJog5NTDYVehOWnyp3Dq3hmmRW2Ird2xp9sf8w4rqfOPj0W_QzM_G27ae0UYm8zLFZHueUj18f)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/pHXJdK43_-uqDqgXepXA8lCx7RvHwZCHcfBHxGWQj2Ue1yKcALs8i0XhbLm4uXntq7LpY_2D0-pT)\
&nbsp;
- XNOR is the complement of XOR and is also equal to the operator `equivalence`.

### 2.1.4 Rules of Boolean Algebra
**1. Commutivity:**
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;&plus;&space;B&space;=&space;B&space;&plus;&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;&plus;&space;B&space;=&space;B&space;&plus;&space;A" title="\large A + B = B + A" /></a>
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A.B&space;=&space;B.A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A.B&space;=&space;B.A" title="\large A.B = B.A" /></a>

**2. Associativity:**
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;&plus;&space;(B&space;&plus;&space;C)&space;=&space;(A&space;&plus;&space;B)&space;&plus;&space;C" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;&plus;&space;(B&space;&plus;&space;C)&space;=&space;(A&space;&plus;&space;B)&space;&plus;&space;C" title="\large A + (B + C) = (A + B) + C" /></a>
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;.&space;(B&space;.&space;C)&space;=&space;(A&space;.&space;B)&space;.&space;C" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;.&space;(B&space;.&space;C)&space;=&space;(A&space;.&space;B)&space;.&space;C" title="\large A . (B . C) = (A . B) . C" /></a>
 
 **3. Distributivity:**
-  <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A.&space;(B&space;&plus;&space;C)&space;=&space;A&space;.&space;B&space;&plus;&space;A&space;.&space;C" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A.&space;(B&space;&plus;&space;C)&space;=&space;A&space;.&space;B&space;&plus;&space;A&space;.&space;C" title="\large A. (B + C) = A . B + A . C" /></a>

**4. Derived Rules From the Truth Tables:**\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/x0bp7URP1-pB3YtQ8a_l8DqAopl0c_eyFxuT4GaErb5ofp0hCsD_lsuRwm5sYf1NsU8GZZMOhJce)

> **Principle of Duality** --> states that if `each AND` is changed to `an OR`, and `each OR` is changed to `an AND`, and `each 1` is changed to `an 0`, and `each 0` is changed to `a 1`, the value of the expression remains the same.

**5. De Morgan's Law:**
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\overline{(A&space;.&space;B)}&space;=&space;\overline{A}&space;&plus;&space;\overline{B}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\overline{(A&space;.&space;B)}&space;=&space;\overline{A}&space;&plus;&space;\overline{B}" title="\large \overline{(A . B)} = \overline{A} + \overline{B}" /></a>
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\overline{(A&space;&plus;&space;B)}&space;=&space;\overline{A}&space;.&space;\overline{B}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\overline{(A&space;&plus;&space;B)}&space;=&space;\overline{A}&space;.&space;\overline{B}" title="\large \overline{(A + B)} = \overline{A} . \overline{B}" /></a>

**6. Shannon's Expansion Theorem:**
 - All instances of a logic variable in a logic function are replaced with a logic value 1, and then the logic function is then multiplied with the logic variable to create `expression 1`.
 - All instance of the same logic variable in a logic function are replaced with logic value 0, and then the logic function is then multiplied with the `complement` of the logic variable to create `expression 2`.
 - `Expression 1` and `Expression 2` are then `OR`ed together.
 - Another expression can be acquired through the duality theorem.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/I-02azOwwmPmNpQtWiB7rRfNRRd2v7O1vC5Kmyn6bo6rRFHhoKJJyNS8jgQoEk9nXJw7v8zd4thw)

### 2.1.5 Combinational Logic Design
 - This is how logic gates for the logic operators look like:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/duzcIehP6XlxeElqiD8e3Avc3VgG7-hzraFFMGFXGv_aD4bp2UWkQsxLoAgddhkGV1F9KxeGQwFt)\
&nbsp;
> **Combinational circuit design** -->  The `values` of `output variables` are dependent on only on the `values` of `input variables`, and independent of previous input values and states.

&nbsp;
![enter image description here](https://lh3.googleusercontent.com/AbAnxEFUhmM34OqauYw_xk6vLACNAkXypLRIQd8j1J0Nu_xRlEH5UGjXruR5XEJgCEE4Cebt-EjD)
 - **Minterm**--> is a `boolean function` consisting of `one instance` of `each input logic variable OR its complement` `ANDed` together.
    - Each variable is `inverted` if there is a corresponding `0` in the truth table and `not inverted` if there is `1`.
    - If the `output logic variable` is true (1), a minterm <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;m\subscript{i}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;m\subscript{i}" title="\large m\subscript{i}" /></a> exists where where i is the` decimal value` of binary number.
    - The `ouput logic variable` can be expressed as the `ORing` of its minterms, in what is called `sum of products`.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/W4gpRm1y2IbhVLeTvMOZcgtYM8ISRbewZHyCfDGhuejNF1dKRUsh2QKpHKWX8ADF2puHrzeky-du)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/AHaAopioS4tRLfzlg3iD92td5uJlxq9NjWY21bSpJWXbsXXqhNfoD0htJviqdVvkE84FiTyMCxgl)\
&nbsp;
 - **Maxterm** -->  is a `boolean function` consisting of `one instance` of each `input logic variable OR its complement` `ORed` together.
     - If the `output logic variable` is false (0), a maxterm <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;M\subscript{i}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;M\subscript{i}" title="\large M\subscript{i}" /></a> exists where i is the `decimal value` of the binary number.
     - Each variable is `inverted` if there is a corresponding `1` in the truth table and `not inverted` if there `0`.
     - The `output logic variable` can be expressed as the `ANDing` of its maxterms, in what is called `product of sums`.\
    &nbsp;
    ![enter image description here](https://lh3.googleusercontent.com/flP6CJBcglC0m99QTvoziIIX1-Is1nUuq91rtcZD4OkF-FGh-Kipoy68ZQ2N3TcPdwpSs1SXfupG)\
&nbsp;
    ![enter image description here](https://lh3.googleusercontent.com/LMLkVHgxufpQCqNliQtzlIVh7XP-IjkJk3porU7IBlsvzUKzrdfc6JDhkvCiVhp8ZeWv9x5dA-LL)
   
 - For `n logic input variables`, there are `2^n minterms and maxterms`.

## 2.3
### 2.3.1 Logic Minimization
- `Sum of products` is expressed in the form of a `two-level` AND-OR design, or a `two-level` NAND-NAND design.
 - `Product of sums` is expressed in the form of a `two-level` OR-AND design, or a `two-level` NOR-NOR design.\
 &nbsp;
 - It is very likely, however, that these expressions are not initially stated in their *`simplest form`*.
 - Logic minimization belongs, however, to the **`NP-complete class`** of problems --> as the number of variables increases, the time to find a solution increases *`exponentially`*.

|Name| Limit |
|--|--|
| Karnaugh Tables (graphical method) | Six or fewer variables. |
| Quine-McCluskey (tabular method) | Not limited in the number of variables and is suited to tackling problems with one or more outputs. |
| Espresso (program) | implements heuristic methods that reduce to the Quine-McCluskey algorithm for small problems.  |
 
### 2.3.2 Karnaugh Tables
 - **Implicant** -->  is a term that covers at `least one true value` and `no false value` for the `function`.
 - **Prime Implicant** --> is an implicant that covers one or more minterms of a function such that the minterms are not all covered by another single implicant.
 - Karnaugh Tables are used to find prime implicants.\
 &nbsp;
 - The sequence in the headings of the rows and columns follow the rule that `consecutive values must vary with a bit`.
 - The division of variables among the columns and rows can be `clockwise` or `anti-clockwise`.
 - `Prime Implicants` can be read as powers of 2: 1,2,4,2^n
 - The `number of variables constraints` are found by deducting the `power` from the read implicant and subtracting it from the `n`.\
 &nbsp;

| Number of Variables | Karnaugh Table |
|--|--|
| 2 | ![enter image description here](https://lh3.googleusercontent.com/wU7rwnn370AEIo-iTj1hemgW-RzVpCI2oHgSHa4pKnxKMdCGHX57R3t0TFxi51f5c1AcCXi8LvKy) |
| 3 | ![enter image description here](https://lh3.googleusercontent.com/4akS6kAks-3hL9QVDYTdRTrpW2t_dsrPwRiK_ZjUWNDMd971YvJ9VbU1i0dOOyb4d8bcymZYSBh6) |
| 4 | ![enter image description here](https://lh3.googleusercontent.com/HEB1Bhl_5BkYmIEWPSldj3jjM636ZP7nQ_wimWi1iBe62KWqzx35Z0iGTqCMxGmc9qEI5H_8z7FG) |

|Number Of Variables | Solved Karnaugh Tables |
|--|--|
| 2 |![enter image description here](https://lh3.googleusercontent.com/WDYbGosKmI2FqMvHgHnOBMhuBR4NlLHfBzdeM8_dp8JDv2T6omzrbcU15yAma6VgfYgikj97RkS7)  |
| 3 | ![enter image description here](https://lh3.googleusercontent.com/HRtwvfx-1OW4_ijhfxcmHUsENmiUG_7oyS5VrR85ZX6Lf-zSUYle43Io1UXRkgIpc5EkmMXNgduP) |
| 4 | ![enter image description here](https://lh3.googleusercontent.com/sgmdFMJS_CixMgj_ufiPCJ2LMWXBxoVUci1P_MWH5gMe9G-_hxhBI_tvlULAFvVo1F9EXQcq6xi3) |
