# Functional Dependencies and Normalization for Relational Databases
- There are two levels at which we can discuss the "goodness" of relational schemas.
  - **First:** logical/conceptual level --> how users interpret the relational schemas and the meaning of their attributes.
  - **Second:** implementation/storage level --> how the tuples in a base relation are stored and updated.
 - Database design may be performed using two approaches:
    - **First:** bottom/up design methodology (`design by synthesis`) -->  considers the basic relationships among individual attributes as the starting point and uses those to construct relation schemas.
    - **Second:** top/down design methodology (`design by analysis`) --> starts with a number of groupings of attributes into relations that exists together naturally, for example, on an `invoice`, a `form`, or a `report`.
       - The relations are then analyzed individually and collectively, leading to further **decomposition** until **desirable properties are met**.

## 10.1 Informal Design Guidelines For Relational Schemas
### 10.1.1 Semantics of the Relation Attributes
- **Figure 10.1**: \
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/DC-onYrNCIBOKpar7zczAH0mm_fm3yTtB2ILrkGNHX9QlBGgB1JC3f3HcAy1POJ7eP-9xpiuAvWZ)\
&nbsp;
 - **Figure 10.2**:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/uzjJTkxgqRbvxoFZrXwgVmpWrMMHrr0s6BFQKvcoqsQ53rtyinHybVp5aTpyIion44Ru_Db-JEri)

#### GUIDELINE 1.
 - Design a relation schema so that it is easy to explain its meaning.
 - Do not combine attributes from multiple entity types and relationship types into a single relation.
 - Intuitively, if a relation schema corresponds to one one entity type or one relationship type, it is straightforward to explain its meaning.
 - Otherwise, if the relation corresponds to a mixture of multiple entities and relationships, *`semantic ambiguities`* will result and the relation cannot be easily explained.\
 &nbsp;
  - **Figure 10.3**:\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/T9fiIYBjzcNRwOj-SaEaOCBwcruqAmrallOXfxmw1FVnjKD1XrdJGjSWqbek7noQzEL4jSw8sa35)
  - **Figure 10.4**:\
  &nbsp;
![enter image description here](https://lh3.googleusercontent.com/zG2YSchCZU-hkUAR-2NBAn6DxyjhWSI3UQs9S84dmZ6D7W5Gq3ZP7jjRf7l135d_n1oXGbydFJFx)\
&nbsp;
 - The relational schema in figure 10.3(a) represents a single employee but includes **additional** information  - namely, the name (**DNAME**)  of the department for which the employee works and the social security number (**DMGRSSN**)  of the department.
 - The relational schema in figure 10.3(b) relates an employee to a project but also includes the employee name (**ENAME**), project name (**PNAME**), and the project location (**PLOCATION**).
 - Although there is nothing wrong with these two relations, they are considered `poor designs` because they violate the Guideline 1 by mixing attributes from distinct real world entities;
    - **EMP_DEPT** mixes attributes of employees and departments.
    - **EMP_PROJ** mixes attributes of employees and projects.
 - They may be used as `views`, but they cause problems when used as base relations.

### 10.1.2 Redundant Information in Tuples and Update Anomalies
 - One goal of schema design is to minimize the `storage space`  used by the base relations.
 - In **EMP_DEPT**, the attribute values pertaining to a particular department (DNUMBER, DNAME, DMGRSSN) are *`repeated`* for ***every employee who works for that department***.
    - In contrast, each department's information appears only one in the **DEPARTMENT** relation.
    - Only the department number (DNUMBER) is repeated in the **Emloyee** relation for each employee who works in that department.

#### Insertion Anomalies
 -  To insert a new employee tuple into the EMP_DEPT, we must include either :
    - The attribute values for the department that the employee works for.
    - Nulls (if the employee does not work for a department as yet).\
  &nbsp;
 - For example, to insert a new tuple for an employee who works in department 5, we must enter the attribute values of department 5 <u>**correctly**</u>  so that they are `consistent` with values for department 5 in other tuples in **EMP_DEPT**.
 - In the design of figure 10.2, we do not have to worry about this consistent problem because we enter only the department number in the employee tuple; all other attribute values of department 5 are recorded only once in the database, as a single tuple in the **DEPARTMENT** relation.\
&nbsp;
 - It is difficult to insert a new department that has `no employees as yet` in the EMP_DEPT relation.
   - The only way is to place null values in the attributes for employee.
   - This causes a problem because **SSN** is the primary key of **EMP_DEPT**.
   - Also, each tuple is supposed to represent an employee entity - `not a department entity`.
   - Moreover, when the first employee is assigned to that department, we do not need this tuple with null values any more.

#### Deletion Anomalies
 - The problem of deletion anomalies is related to the second insertion anomaly situation discussed earlier.
 - If we delete from **EMP_DEPT** an employee tuple that happens to represent the last employee working for a particular department, the `information concerning that department` is `lost` forever from that database. 

### Modification Anomalies
 - In **EMP_DEPT**, if we change the value of one of the attributes of a particular department- say the manager of department 5 - we must update the tuples of <u>all employees</u> who work in that department; otherwise the database will be inconsistent.
 - If we fail to update some tuples, the same department will be shown to have `two different values` for manager in different employee tuples, which would be wrong.

### Guideline 2
- Design the base relation schemas so that no insertion, deletion or modification anomalies are present in the relations.
- If any anomalies are present, `(1) note them clearly` and make sure that `(2) the programs that update the database will operate correctly`.
- In general, it is advisable to use **anomaly free base relations** and to specify `views` that **include the joins** for placing together the attributes frequently referenced in important queries.

### 10.1.3 Null Values in Tuples
 - If many of the attributes do not apply to all tuples in the relation, we end up with many nulls in those tuples.
     1. This can waste space at storage level.
     2. This may also lead to problems with understanding the meaning of the attributes.
     3. This may also lead to problems with specifying JOIN operations at the logical level.
     4. Another problem with nulls is how to account for them when aggregate operations such as COUNT or SUM are applied.

#### Multiple Interpretations
 - The attribute does not apply to this tuple.
 - The attribute for this tuple is unknown.
 - The value is known but absent; that is, it has not been recorded yet.
#### GUIDELINE 3.
 - As far as possible, avoid placing attributes in a base relation whose values may frequently be null.
 - If nulls are unavoidable, make sure that they apply in exceptional cases only and do not apply to a majority of the tuples in the relation.\
 &nbsp;
 - If only 10 percent of the employees have individual offices, there is little justification for including an attribute **OFFICE_NUMBER** in the **Employee** relation.
 - Rather, a relation **EMP_OFFICES(ESSN, OFFICE_NUMBER)** can be created to include tuples for only the employees with individual offices.

### 10.1.4 Generation of Spurious Tuples 
 - Consider the two relation schemas **EMP_LOCS** and **EMP_PROJ1** instead of **EMP_PROJ** used previously.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/KIgEUpbMxKoBaxV-xscOaEVYpXllT07iswX69fKTbfSNXc0iVMNUYGf7AHaWeGcnTYlzrp5kJcHf)\
 &nbsp;
  - This produces a particularly bad schema design because we `cannot recover the information` that was originally in **EMP_PROJ** from **EMP_PROJ1** and **EMP_LOCS**.
  - If we attempt a `NATURAL OPERATION`on **EMP_PROJ1** and **EMP_LOCS**, the result produces `many more tuples` than the original set of tuples in **EMP_PROJ**.
  - Additional tuples that were not in **EMP_PROJ** are called `spurious tuples` because they represent spurious or wrong information that is not valid.
  - PLOCATION is neither a primary key nor a foreign key in either **EMP_LOCS** or **EMP_PROJ1**.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/CXXICdTPT62K_9DQ1DOOKmkR5icxcKclouj02JfT5an6bLyzGgvA4vOo9ENJvMfDUqhMW2e_SgXN)

### GUIDELINE 4
 - Design relation schemas so that they can be joined with `equality conditions` on attributes that are `either primary keys or foreign keys` in a way that guarantees that no spurious tuples are generated.

## 10.2 Functional Dependencies
### 10.2.1 Definition of Functional Dependency
 - Universal relation schema:\
 <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;R&space;=&space;\{A_1,A_2,....,A_n\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;R&space;=&space;\{A_1,A_2,....,A_n\}" title="\large R = \{A_1,A_2,....,A_n\}" /></a>
- A functional dependency is a **constraint** between **two sets** of **attributes** from the database.
- Denoted by <a href="https://www.codecogs.com/eqnedit.php?latex=X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/gif.latex?X&space;\rightarrow&space;Y" title="X \rightarrow Y" /></a> where X and Y are subsets of R.
- The constraint is that, for any two tuples <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t_1" title="\large t_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t_2" title="\large t_2" /></a> in r that have <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t_1[X]&space;=&space;t_2[X]" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t_1[X]&space;=&space;t_2[X]" title="\large t_1[X] = t_2[X]" /></a>, they must also have <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t_1[Y]&space;=&space;t_2[Y]" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t_1[Y]&space;=&space;t_2[Y]" title="\large t_1[Y] = t_2[Y]" /></a>.
- This means that the values of the Y component of a tuple in *r* depend on, or are ***determined by***, the values of the X component.
- Alternatively, the values of the X component of a tuple uniquely (or ***functionally***) ***determine*** the values of the Y component.

#### Notes
 - If a constraint on R states that there cannot be more than one tuple with a give X value in any relation instance <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r(R)" title="\large r(R)" /></a> - that is, X is a **candidate key** of R - this implies that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;Y" title="\large X \rightarrow Y" /></a> for any subset of attributes *Y* of *R*.
 - If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;Y" title="\large X \rightarrow Y" /></a>, this does not say whether or not <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;Y&space;\rightarrow&space;X" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;Y&space;\rightarrow&space;X" title="\large Y \rightarrow X" /></a> in *R*.\
 &nbsp;
  - A functional dependency is a **property** of **semantics** or **meaning of the attributes**.
  - The database designers will use their understanding of the semantics of the attributes of R - that is how, how they relate to one another - to specify the functional dependencies that should hold on ***all*** relation states (extensions) r of R.
  - Relation extensions <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r(R)" title="\large r(R)" /></a> that satisfy the functional dependency constraints are called the **legal relation states** (or **legal extensions**) of *R*.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/UtFEq_Ow07kpWF9-BVLbOTRsnkLvsPzG52Z_Ppt-A9DXYgf57pJEnKzPV7PeNfznu-RI-r4giw7R)
 - From the semantics of the attributes, we know that the following functional dependencies should hold:
    - (a) <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;SSN&space;\rightarrow&space;ENAME" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;SSN&space;\rightarrow&space;ENAME" title="\large SSN \rightarrow ENAME" /></a>
    - (b) <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;PNUMBER&space;\rightarrow&space;\{PNAME,&space;PLOCATION\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;PNUMBER&space;\rightarrow&space;\{PNAME,&space;PLOCATION\}" title="\large PNUMBER \rightarrow \{PNAME, PLOCATION\}" /></a>
    - (c) <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{SSN,&space;PNUMBER\}&space;\rightarrow&space;HOURS" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{SSN,&space;PNUMBER\}&space;\rightarrow&space;HOURS" title="\large \{SSN, PNUMBER\} \rightarrow HOURS" /></a>
 - A functional dependency is a ***property*** of the relation schema *R*, not of a particular legal relation state r of R.
 - Hence, an FD cannot be `inferred automatically` from a `relation extension r` but must be `defined explicitly` by someone who knows the semantics of the attributes of R.

#### Example
![enter image description here](https://lh3.googleusercontent.com/tanR3QHbK6jMjeGUxBLYMeVu8GRN2Gcrk1esNgVyfutIa3ktAjuXgxe9-0qSknL3OrlU367OdKAV)\
&nbsp;
 - Although at first glance we may think that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;TEXT&space;\rightarrow&space;COURSE" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;TEXT&space;\rightarrow&space;COURSE" title="\large TEXT \rightarrow COURSE" /></a>, we cannot confirm this unless we know that it is true ***for all possible legal states*** of TEACH.
 - It is, however, sufficient to demonstrate a *single counterexample* to disprove a functional dependency.
 - For example, because 'Smith'  teaches both 'Data structures' and 'Data Management', we can conclude that **TEACHER** *does not* determined Course.

### 10.2.2 Inference Rules for Functional Dependencies
- We denote by **F** the **set** of **functional dependencies FD** that are specified on relation schema **R**.
- Numerous other functional dependencies hold in **all** legal relation instances that satisfy the dependencies in **F**. Those other dependencies can be `inferred` or `deduced` from the FDs in F.\
&nbsp;
 - For example, 
    - If each department has one manager, so that the so that **DEPT_NO** uniquely determines **MANAGER_SSN** (<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;DEPT\_NO&space;\rightarrow&space;MGR\_SSN" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;DEPT\_NO&space;\rightarrow&space;MGR\_SSN" title="\large DEPT\_NO \rightarrow MGR\_SSN" /></a>).
    - And a Manager has a unique phone number called **MGR_PHONE**(<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;MGR\_SSN&space;\rightarrow&space;MGR\_PHONE" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;MGR\_SSN&space;\rightarrow&space;MGR\_PHONE" title="\large MGR\_SSN \rightarrow MGR\_PHONE" /></a>).
    - Then, these two dependencies together imply that (<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;DPT\_NO&space;\rightarrow&space;MGR\_PHONE" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;DPT\_NO&space;\rightarrow&space;MGR\_PHONE" title="\large DPT\_NO \rightarrow MGR\_PHONE" /></a>).
    - This is an inferred FD and need not be `explicitly stated` in addition to the two given FDs.

#### DEFINITION
- Formally, the set of all dependencies that include **F** as well as all dependencies that can be inferred from F is called the **closure** of **F**.
- It is denoted by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F^&plus;" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F^&plus;" title="\large F^+" /></a>.

#### Example
- Suppose that we specify the following set F of obvious functional dependencies on the relation schema of 10.3(a).\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/3mWARlbZ411oaCHCuE_NJMTZhM2pqkDtA-ICAb7D-djwFQAR2v_8gh3TepKKmq1-HPyrlRaDawmn)\
&nbsp;
 - Some of the functional dependencies that we can infer from F are the following:\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/jgMujoWdv2CYKmgWSsmCJjdXvEGakxaerm3GsdgguLQSH-oSO0jeSLeDP7HbjmCRhuDb6yR2qjJn)
  - An FD <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;Y" title="\large X \rightarrow Y" /></a> is inferred from a set of dependencies F specified on R if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;Y" title="\large X \rightarrow Y" /></a> holds in every legal relation state r of R.
  - That is, whenever r satisfies all the dependencies in F, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;Y" title="\large X \rightarrow Y" /></a> also holds in r.\
 &nbsp;
  - We use the notation <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F&space;\models&space;X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F&space;\models&space;X&space;\rightarrow&space;Y" title="\large F \models X \rightarrow Y" /></a> to denote that the functional dependency <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;Y" title="\large X \rightarrow Y" /></a> is inferred from the set of functional dependencies F.

#### Abbreviated Notations
  - We concatenate attribute variables and drop the commas for convenience.
  - Hence, the FD <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{X,Y\}&space;\rightarrow&space;Z" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{X,Y\}&space;\rightarrow&space;Z" title="\large \{X,Y\} \rightarrow Z" /></a> is abbreviated to <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;XY&space;\rightarrow&space;Z" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;XY&space;\rightarrow&space;Z" title="\large XY \rightarrow Z" /></a>.
  - The FD <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{X,Y,Z\}&space;\rightarrow&space;\{U,V\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{X,Y,Z\}&space;\rightarrow&space;\{U,V\}" title="\large \{X,Y,Z\} \rightarrow \{U,V\}" /></a> is abbreviated to <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;XYZ&space;\rightarrow&space;UV" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;XYZ&space;\rightarrow&space;UV" title="\large XYZ \rightarrow UV" /></a>.

#### Inference Rules
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;$&space;IR1&space;(reflexive&space;rule):&space;if&space;$&space;X&space;\supseteq&space;Y$,&space;then&space;$&space;X&space;\rightarrow&space;Y." target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;$&space;IR1&space;(reflexive&space;rule):&space;if&space;$&space;X&space;\supseteq&space;Y$,&space;then&space;$&space;X&space;\rightarrow&space;Y." title="\large $ IR1 (reflexive rule): if $ X \supseteq Y$, then $ X \rightarrow Y." /></a>
   - The reflexive rule can also be stated as <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;X" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;X" title="\large X \rightarrow X" /></a>; that is, any set of attributes functionally determines itself.
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;$&space;IR2&space;(augemntation&space;rule):&space;\{X&space;\rightarrow&space;Y\}&space;\models&space;XZ&space;\rightarrow&space;YZ." target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;$&space;IR2&space;(augemntation&space;rule):&space;\{X&space;\rightarrow&space;Y\}&space;\models&space;XZ&space;\rightarrow&space;YZ." title="\large $ IR2 (augemntation rule): \{X \rightarrow Y\} \models XZ \rightarrow YZ." /></a> 
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;$&space;IR3&space;(transitive&space;rule):&space;\{X&space;\rightarrow&space;Y,&space;Y&space;\rightarrow&space;Z\}&space;\models&space;X&space;\rightarrow&space;Z." target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;$&space;IR3&space;(transitive&space;rule):&space;\{X&space;\rightarrow&space;Y,&space;Y&space;\rightarrow&space;Z\}&space;\models&space;X&space;\rightarrow&space;Z." title="\large $ IR3 (transitive rule): \{X \rightarrow Y, Y \rightarrow Z\} \models X \rightarrow Z." /></a>
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;$&space;IR4&space;(decomposition,&space;or&space;projective,&space;rule):&space;\{X&space;\rightarrow&space;YZ\}&space;\models&space;X&space;\rightarrow&space;Y." target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;$&space;IR4&space;(decomposition,&space;or&space;projective,&space;rule):&space;\{X&space;\rightarrow&space;YZ\}&space;\models&space;X&space;\rightarrow&space;Y." title="\large $ IR4 (decomposition, or projective, rule): \{X \rightarrow YZ\} \models X \rightarrow Y." /></a>.
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;$&space;IR5&space;(union,&space;or&space;additive,&space;rule):&space;\{X&space;\rightarrow&space;Y,&space;X&space;\rightarrow&space;Z\}&space;\models&space;X&space;\rightarrow&space;YZ." target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;$&space;IR5&space;(union,&space;or&space;additive,&space;rule):&space;\{X&space;\rightarrow&space;Y,&space;X&space;\rightarrow&space;Z\}&space;\models&space;X&space;\rightarrow&space;YZ." title="\large $ IR5 (union, or additive, rule): \{X \rightarrow Y, X \rightarrow Z\} \models X \rightarrow YZ." /></a>
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;$&space;IR6&space;(pseudotransitive&space;rule):&space;\{X&space;\rightarrow&space;Y,&space;WY&space;\rightarrow&space;Z\}&space;\models&space;WX&space;\rightarrow&space;Z." target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;$&space;IR6&space;(pseudotransitive&space;rule):&space;\{X&space;\rightarrow&space;Y,&space;WY&space;\rightarrow&space;Z\}&space;\models&space;WX&space;\rightarrow&space;Z." title="\large $ IR6 (pseudotransitive rule): \{X \rightarrow Y, WY \rightarrow Z\} \models WX \rightarrow Z." /></a>\
&nbsp;
##### IR1
 - The reflexive rule states that a set of attributes always determines itself or any of its subsets, which is obvious.
 - Because IR1 generates dependencies that are always true, such dependencies are called ***trivial***.
 - Formally, a functional dependency <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;Y" title="\large X \rightarrow Y" /></a> is ***trivial*** if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\supseteq&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\supseteq&space;Y" title="\large X \supseteq Y" /></a>; otherwise, it is ***nontrivial***.

##### IR2
- The augmentation rule (IR2) says that adding the same set of attributes to both the left- and right- hand sides of a dependency results in another valid dependency.
##### IR3
- According to IR3, functional dependencies are transitive.
##### IR4
- The decomposition rule (IR4) says that we can remove attributes from the right hand side of a dependency.
- Applying this rule repeatedly can decompose the FD <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;\{A_1,A_2,...,A_n\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;\{A_1,A_2,...,A_n\}" title="\large X \rightarrow \{A_1,A_2,...,A_n\}" /></a> into the set of dependencies <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{X&space;\rightarrow&space;A_1,X&space;\rightarrow&space;A_2,&space;....,X&space;\rightarrow&space;A_n\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{X&space;\rightarrow&space;A_1,X&space;\rightarrow&space;A_2,&space;....,X&space;\rightarrow&space;A_n\}" title="\large \{X \rightarrow A_1,X \rightarrow A_2, ....,X \rightarrow A_n\}" /></a>.
##### IR5
- The union rule (IR5) allows us to do the opposite; we can combine a set of dependencies <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{X&space;\rightarrow&space;A_1,&space;X&space;\rightarrow&space;A_2,....,X&space;\rightarrow&space;A_n\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{X&space;\rightarrow&space;A_1,&space;X&space;\rightarrow&space;A_2,....,X&space;\rightarrow&space;A_n\}" title="\large \{X \rightarrow A_1, X \rightarrow A_2,....,X \rightarrow A_n\}" /></a> into the single FD <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;\{A_1,A_2,....,A_n\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;\{A_1,A_2,....,A_n\}" title="\large X \rightarrow \{A_1,A_2,....,A_n\}" /></a>.
***
 - It has been shown by **Armstrong** (1974) that inference rules IR1 through IR3 are **sound** and **complete**.
    - IR1 to IR3 are called **Armstrong's inference rules**. 
 - **Sound:** we mean that given a set of functional dependencies F specified on a relation schema R, any dependency that we can infer from F by using IR1 through IR3 holds in every relation state r that satisfies the dependencies in F.
 - **Complete:** we mean that using IR1 through IR3 repeatedly to infer dependencies until no more dependencies can be inferred results in the complete set of ***all possible dependencies*** that can be inferred from F.
    - In other words, the set of dependencies <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F^&plus;" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F^&plus;" title="\large F^+" /></a>, which we called the **closure of F**, can be determined by using only inference rules IR1 through IR3.
***
##### Systematic Way to Determine Additional Functional Dependencies
 - Determine each set of attributes <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X" title="\large X" /></a> that appears as a `left-hand side` of some functional dependency.
 - And then determine the set of `all attributes` that are dependent on <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X" title="\large X" /></a>.
 - Thus, for each set of attributes X, we determine the set <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X^&plus;" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X^&plus;" title="\large X^+" /></a> of attributes that are functionally determined by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X" title="\large X" /></a> based on F.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X^&plus;" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X^&plus;" title="\large X^+" /></a> is called the closure of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X" title="\large X" /></a> under F.
 ##### Algorithm
 ![enter image description here](https://lh3.googleusercontent.com/_bK_GTd-8rMO_7ElcHsG-J5FQ5Xd3xO7WvUElLXaUpWZV6ABQy0BOfZYLZjVJxyuVhvLIASFg3Un)\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/7oOWjDvWEzQ5a8X-qlwCH4z7ekctRul_CGyf0u1x4YzVm07J-4-mNoRCw9AesTq92Vq8NWgCuWn0)

### 10.2.3 Equivalence of Sets of Functional Dependencies
#### DEFINITION 1
- A  set of functional dependencies *F* is said to **cover** another set of functional dependencies *E* if every FD in *E* is also in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F^&plus;" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F^&plus;" title="\large F^+" /></a>.
- That is, if every dependency in *E* can be **inferred** from *F*; alternatively we can say that *E* is **covered** by *F*.
#### DEFINITION 2
- Two sets of functional dependencies *E* and *F* are equivalent if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;E^&plus;&space;=&space;F^&plus;" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;E^&plus;&space;=&space;F^&plus;" title="\large E^+ = F^+" /></a>.
- Hence, equivalence means that every FD in E can be inferred from F, and every FD in F can be inferred from E.
- That is, E is equivalent to F if both the conditions E covers F and F covers E hold.

## 10.3 Normal Forms Based On Primary Keys
 - Most practical relational design projects take one of the following two approaches:
    - First perform a conceptual schema design using a conceptual model such as ER, EER and then map the conceptual design into a set of relations.
    - Design the relations based in external knowledge derived from an existing implementation of files or forms or reports.
### 10.3.1 Normalization of Relations
- The ***normalization process***, as first proposed by `Codd`, takes a relation schema through a series of tests to "certify" whether it satisfies a certain normal form.
- The process, which proceeds in a `top-down fashion` by evaluating each relation against the criteria for normal forms and decomposing relations as necessary, can thus be considered as `relational design by analysis`.\
&nbsp;
 - **Normalization of data** can be looked upon as a process of analyzing the given relation schemas based in their `FDs` and `primary keys`  to achieve the desirable properties:
     - Minimizing redundancy.
     - Minimizing the insertion, deletion, and update anomalies.
  - Unsatisfactory relation schemas that do not meet certain conditions - the normal form tests  - are **decomposed** into smaller relation schemas that meet the tests and hence possess the desirable properties.
  - The process of normalization through decomposition must also confirm the existence of `additional properties` that the relation schemas, `taken together`, `should posses`:
     - The **lossless join** or **nonadditive join property**, which guarantees that the spurious tuple generation problem does not occur with respect to the relation schemas created after decomposition.
     - The **dependency preservation property**, which ensures that each functional dependency is represented in some individual relation resulting after decomposition.
### 10.3.2 Practical Use of Normal Forms
- Most practical design projects acquire existing designs of databases from previous designs, designs in legacy models, or from existing files.
> Although several higher normal forms have been defined, such as `4NF` and `5NF`, the practical utility of these normal forms becomes questionable when the constraints on which they are based are `hard to understand` or `detect` by the database designers and users who must discover these constraints.
- Thus, database design as practiced in industry today pays particular attention only up to `3NF`,`BCNF`, or `4NF`.     
- Another point worth noting is that the database designers need not normalize to the highest possible normal form.
   - Relations may be left in a lower normalization status, such as 2NF, for **performance reasons**.

### 10.3.3 Definition of Keys and Attributes Participating in Keys
#### Definition of Keys and Superkeys
- A **superkey** of a relational schema <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R&space;=&space;\{A_1,A_2,....,A_n\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R&space;=&space;\{A_1,A_2,....,A_n\}" title="\large R = \{A_1,A_2,....,A_n\}" /></a> is a set of attributes <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;\subset&space;R" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;\subset&space;R" title="\large S \subset R" /></a> with the property no two tuples <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t_1" title="\large t_1" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t_2" title="\large t_2" /></a> in any legal relation state r of R will have <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;t_1[S]&space;=&space;t_2[S]" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;t_1[S]&space;=&space;t_2[S]" title="\large t_1[S] = t_2[S]" /></a>.
- A **key** K is a superkey with the additional property that removal of any attribute from K will cause K not to be a superkey any more.
   - A **key** is minimal.
   - If we have a key <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;K&space;=&space;\{A_1,A_2,...,A_k\}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;K&space;=&space;\{A_1,A_2,...,A_k\}" title="\large K = \{A_1,A_2,...,A_k\}" /></a> of R, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;K&space;-&space;{A_i}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;K&space;-&space;{A_i}" title="\large K - {A_i}" /></a> is not a key of R for any <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A_i" title="\large A_i" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;1<=A_i<=k" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;1<=A_i<=k" title="\large 1<=A_i<=k" /></a>.\
 &nbsp;
  - If a relation schema has more than one key, each is called a **candidate key**.
  - One of the candidate keys is *arbitrarily* designated to be the **primary key**, and the others are called **secondary keys**.
### Definition of Prime Attribute
- An attribute of relation schema R is called a **prime attribute** of R if it is a member of some *candidate key* of R.
- An attribute is called **nonprime** if if it is `not a prime attribute` - that, it is not a member of any candidate key.

### 10.3.4 First Normal Form
 - It is now considered to be part of the formal definition of a relation in the `basic (flat relational model)`.
 - Historically, it was defined to disallow:
    - Multivalued attributes.
    - Composite attributes.
    - Their combinations.
  - It states that the domain of an attribute must include only **atomic (simple,indivisible)** values  and that the value of any attribute in a tuple must be a **single value** from the domain of that domain.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/VgODJn7qWxE3At1iVTj-2whlQcF48MpAU-wavAXLw88AaHpwQVyNY98n2-igaqwJWc7bi5foXah7)
 - There are two ways to look at the **DLOCATIONS** attribute:
     - The domain of **DLOCATIONS** contains atomic values, but some tuples can have a set of these values.
        -  In this case, **DLOCATIONS** is *not* functionally dependent on the primary key **DNUMBER**.
      - The domain of **DLOCATIONS** contains sets of values and hence is `nonatomic`.
         - In this case, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;DNUMBER&space;\rightarrow&space;DLOCATION" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;DNUMBER&space;\rightarrow&space;DLOCATION" title="\large DNUMBER \rightarrow DLOCATION" /></a>.

##### Three ways to Achieve First Normal Form
1. Remove the attribute **DLOCATIONS** that violates 1NF and place it in a separate relation DEPT_LOCATIONS along with the primary key **DNUMBER** of **DEPARTMENT**.
2. Expand the key so that there will be a separate tuple in the original **DEPARTMENT** relation for each location of a department. In this case, the primary key becomes the combination {DNUMBER,DLOCATION}. This solution has the disadvantage of introducing *redundancy* in the relation.
3. If a *maximum number of values* is known for the attribute - for example, if it is known that at most three locations can exist for a department - replace the **DLOCATIONS** attribute by three attributes: `DLOCATION1, DLOCATION2, DLOCATION3`. This solution has the disadvantage of introducing **null values** if most departments have fewer than three locations.

### 10.3.5 Second Normal Form
> Second normal form is based on the concept of *full functional dependency*.
- A functional dependency <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;Y" title="\large X \rightarrow Y" /></a> is a **full functional dependency** if removal of any attributes *A* from *X* means that the dependency `does not hold any more`.
- That is, for any attribute <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;\in&space;X" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;\in&space;X" title="\large A \in X" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(X&space;-&space;\{A\})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(X&space;-&space;\{A\})" title="\large (X - \{A\})" /></a> **does not** functionally determine Y.\
&nbsp;
- A functional dependency <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;Y" title="\large X \rightarrow Y" /></a> is a **partial dependency** if some attribute <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;\in&space;X" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;\in&space;X" title="\large A \in X" /></a> can be removed from X and the dependency still holds; that is, for some <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;\in&space;X" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;\in&space;X" title="\large A \in X" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(X&space;-&space;\{A\})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(X&space;-&space;\{A\})" title="\large (X - \{A\})" /></a> functionally determines Y.\
&nbsp;
#### Example
- In Figure 10.3(b), 
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{SSN,PNUMBER\}&space;\rightarrow&space;HOURS" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{SSN,PNUMBER\}&space;\rightarrow&space;HOURS" title="\large \{SSN,PNUMBER\} \rightarrow HOURS" /></a> is a full dependency (neither <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;SSN&space;\rightarrow&space;HOURS" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;SSN&space;\rightarrow&space;HOURS" title="\large SSN \rightarrow HOURS" /></a> NOR <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;PNUMBER&space;\rightarrow&space;HOURS" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;PNUMBER&space;\rightarrow&space;HOURS" title="\large PNUMBER \rightarrow HOURS" /></a> holds).
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\{SSN,PNUMBER\}&space;\rightarrow&space;ENAME" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\{SSN,PNUMBER\}&space;\rightarrow&space;ENAME" title="\large \{SSN,PNUMBER\} \rightarrow ENAME" /></a> is partial because <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;SSN&space;\rightarrow&space;ENAME" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;SSN&space;\rightarrow&space;ENAME" title="\large SSN \rightarrow ENAME" /></a> holds.

#### DEFINITION
- A relation schema R is in 2NF if `every nonprime attribute A` in R is fully functionally dependent on the primary key of R.\
&nbsp;
 - The test for 2NF involves testing for functional dependencies whose left-hand side attributes are part of the primary key.
 - If the primary key contains a single attribute, the `test need not be applied at all`.\
&nbsp;
 - The **EMP_PROJ** relation in figure 10.3(b) is in 1NF but is not in 2NF.
 - The nonprime attribute **ENAME** violates 2NF because of FD2, so do the nonprime attributes **PNAME** and **PLOCATION** because of FD3.

#### Normalizing non 2NF relation schemas
- If a relation schema is not in 2NF, it can be "second normalized" or "2NF normalized" into a number of 2NF relations in which nonprime attributes are associated only with the part of the primary key on which they are fully functionally dependent.
- The functional dependencies FD1, FD2, FD3 hence lead to the decomposition of **EMP_PROJ** into the three relation schemas EP1, EP2, EP3, each of which is in 2NF.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/GoSinhRTb4kywLl0mLgax9V6LhXtwreb51mvD23vd5rfHdfPv6XoC0k0hd7HaUvq9DOr-p0AJ1F6)

## 10.3.6 Third Normal Form
> Third normal form is based on the concept of **transitive dependency**.
 - A functional dependency <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;Y" title="\large X \rightarrow Y" /></a> in a relation schema is a **transitive dependency** if there is a set of attributes *Z* that is `neither a candidate key` nor a `subset of any key` of *R*, and both <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;Z" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;Z" title="\large X \rightarrow Z" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;Z&space;\rightarrow&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;Z&space;\rightarrow&space;Y" title="\large Z \rightarrow Y" /></a> . \
 &nbsp;
  - The dependency <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;SSN&space;\rightarrow&space;DMGRSSN" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;SSN&space;\rightarrow&space;DMGRSSN" title="\large SSN \rightarrow DMGRSSN" /></a> is transitive through **DNUMBER** in **EMP_DEPT** of figure 10.3(a) because both the dependencies <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;SSN&space;\rightarrow&space;DNUMBER" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;SSN&space;\rightarrow&space;DNUMBER" title="\large SSN \rightarrow DNUMBER" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;DNUMBER&space;\rightarrow&space;DMGRSSN" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;DNUMBER&space;\rightarrow&space;DMGRSSN" title="\large DNUMBER \rightarrow DMGRSSN" /></a> hold and **DNUMBER** is neither a key itself nor a subset of the key of **EMP_DEPT**.

#### DEFINITION 
- According to Codd's original definition, a relation schema *R* is in **3NF** if it:
   -  Satisfies **2NF**.
   - No nonprime attribute of *R* is transitively dependent on the primary key. 
 - The relation schema **EMP_DEPT** in 10.3(a) is in 2NF but not in 3NF.
 - Because of the transitive dependency of DMGRSSN and DNAME on SSN through DNUMBER.\
&nbsp;
 - We can normalize **EMP_DEPT** by decomposing it into the the two **3NF** relation schemas **ED1** and **ED2**.
 - Intuitively, we can see that **ED1** and **ED2** represent `independent entities facts about employees and departments`.
 - A **NATURAL JOIN** operation on ED1 and ED2 will recover the original relation EMP_DEPT without generating spurious tuples.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/XbnnwYbr1PUKEhqsBgmucDZ8F03klGtNlooPcpJiQOzJvvoj2m0QIebWx0SDiV4sOece8kQNn8ZC)
 ## 10.4 General Definitions Of Second And Third Normal Forms
 ### 10.4.1 General Definition of Second Normal Form
  - A relation schema *R* is in **second normal form (2NF)** if every nonprime attribute A in R is not partially functionally dependent on any key of R.\
 &nbsp;
  - Suppose that there are two candidate keys: 
     1. **PROPERTY_ID#** (unique across counties for the entire state).
     2. **{COUNTY_NAME, LOT#}** (unique only within each county).
 - We choose **PROPERTY_ID#** to be the primary key, thus it is underlined.
 - No other consideration is given to the primary key over the other candidate key.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/OE4PCFX7rPDUSiprR6ZO5MKx40Af6OGntIfbmEDiWyuhpYqLvL4OqBYt6jgg9Nx6MG8NnmMt9Tpc)
 - FD3 says that the tax rate is fixed for a given county.
 - FD4 says that the price of of a lot is determined by its regardless of which country it is in.\
 &nbsp;
  - This violates the general definition of 2NF because **TAX_RATE** is partially dependent on the candidate key **{COUNTY_NAME, LOT#}**, due to FD3.
  - To normalize LOTS into 2NF, we decompose it into two relations LOTS1 and LOTS2.
### 10.4.2 General Definition of Third Normal Form
#### DEFINITION
- A relational schema *R* is in **third normal form (3NF)** if, whenever a *nontrivial* functional dependency <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\rightarrow&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\rightarrow&space;A" title="\large X \rightarrow A" /></a> holds in R, 
  - Either (a) X is a superkey of R, or (b) A is a prime attribute of R.\
&nbsp;
 - FD4 in LOTS1 violates 3NF because **AREA** is not a superkey and **PRICE** is not a prime attribute.
 - E construct LOTS1A by removing the attributes **PRICE** that violates 3NF from **LOTS1** and placing it with AREA.
## 10.5 BOYCE - CODD Normal Form
- Boyce Codd normal form was proposed as a simpler form of 3NF, but it was found to be stricter than 3NF.
- That is every relation in BCNF is also in 3NF; 
  - However, a relation in 3NF is **not necessarily** in BCNF.
 - Intuitively, we can see the need for a stronger normal form than 3NF by going back to the **LOTS** relation schema of Figure 10.11a with its four functional dependencies FD1 through FD4.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/5bdAFvqRUZ4bxuYjmA1nOSOBtXQGnJ6UrLaeVAjS5R_ks7qCKBEe8HZoTksfskh0KvuHEnAauqPB)
 - Suppose that we have thousands of lots in the relation but the lots are from only two countries: Deklab and Fulton.
    - Suppose also that lot sizes in `Deklab Country` are only `0.5,0.6,0.7,0.8,0.9 and 1.0` acres.
    - Whereas lot sizes in `Fulton Country` are restricted to `1.1,1.2,....1.9 and 2.0` acres.
    - In such a situation we would have the additional functional dependency FD5: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;AREA&space;\rightarrow&space;COUNTY\_NAME" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;AREA&space;\rightarrow&space;COUNTY\_NAME" title="\large AREA \rightarrow COUNTY\_NAME" /></a>.
  - If we add this to the other dependencies, the relation schema LOTS1A still is in 3NF because **COUNTY_NAME** is a prime attribute.\
 &nbsp;
  - The area of a lot that determines the county, as specified by FD5, can be represented by 16 tuples in a separate relation R(AREA, COUNTY_NAME), since there are only 16 possible AREA values.
  - This representation reduces the redundancy of repeating the same information in the thousands of **LOTS1A** tuples.
  - BCNF is a stronger normal form that would disallow **LOTS1A** and suggest the need for `decomposing` it.

### DEFINITION
- A relation schema R is in BCNF normal form if whenever a *nontrivial* functional dependency  <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;X&space;\rightarrow&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;X&space;\rightarrow&space;A" title="\large X \rightarrow A" /></a> holds in R, then X is a superkey of R.\
&nbsp;
- FD5 violates BCNF in **LOTS1A** because `Area` is not a `superkey` of R.
- This decomposition loses the functional dependency FD2 because its attributes no longer coexist in the same relation after decomposition.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/84Jv99yow7hf_djk8lNCZgEpYZQ5XoO4IhmDGv2LvEZxDR7cYceKIrNJsmWvKp1-J-rQ_bFIO9cE)

### Another Example
- Consider Figure 10.13 which shows a relation TEACH wit the following dependencies:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/YPWh6wqVSLRg57WHdeUz4gTxldd9ViFF5YYR-00qhkaNYeqk4YmDDvUvYRPgbgAS--myY0MjjEZO)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/oRrSzZ367VCofARpZ6DIBZ_DIdi_HWiKF6EmFWcxZ8AsqQY5KeLwHFQ453vSnu_jSLKNBO-iurgq)
  - Note that {STUDENT, COURSE} is a candidate key.
  - Therefore, Instructor is not a superkey.
  - Decomposition of this relation schema is not straightforward because it may be decomposed into three following possible pairs:\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/jLXZdFikL3FTGArf1JN6a6ctZOe2D8wnxevduP6pSKCsOPauLMy9zu2rYCraqYImtHcn9d4EHFUv)
   - All three decompositions "lose" the functional dependency FD1.
   - The desirable decompostion of those is just 3, because it will not generate spurious tuples after a join.