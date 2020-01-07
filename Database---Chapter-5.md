# Database - Chapter 5
> Current popular relational DBMS include:
> 1. DB2 AND Informix Dynamic Server ( from `IBM`).
> 2. Oracle and Rdb ( from `Oracle` ).
> 3. SQL Server and Access ( from `Microsoft `).

- In the formal relational model terminology:
  - A `row` is called a `tuple`.
  - A `column header` is called an `attribute`.
  - The `table` is called a `relation`.
  - The `degree (or arity)` of a relation is the `number of attributes n` of its relation schema.
	    
## 5.1.1 Domains, Attributes, Tuples and Relations
 - **Domain (D)** --> a set of atomic values where the value is indivisible.
 - A **data type** and **name** and **logical definition** can be specified for each domain.
 - It is possible for multiple attributes to have the same domain because the different attributes define different roles or interpretation of the domain.

|Domain Name| Logical Definition |
|--|--|
| USA_phone_numbers | The set of ten-digit phone numbers valid in the United States. |
| Local_phone_numbers| The set of seven-digit phone numbers valid within a particular area code in the United States. |
| Social_securiry_numbers | The set of valid nine-digit social security numbers.  |
|  Names |  The set of character strings that represent names of persons. | 
|Grade_point_averages | Possible values of computed grade point averages; each must be a real (floating-point) number between 0 and 4. |
| Employee_ages |Possible ages of employees of a company; each must be a value between 15 and 80 years old.  |
|Academic_department_names | The set of academic department names in a university, such as Computer Science, Economics, and Physics. |
| Academic_department_codes  |The set of academic department codes, such as CS, ECON, and PHYS.   |


- **Example:** STUDENT(Name, SSN, HomePhone, Address, OfficePhone, Age, GPA).
   - If we include the `data types`--> STUDENT(Name: string, SSN: string, HomePhone: string, Address: string, OfficePhone: string, Age: integer, GPA: real).
   - If we describe the `name` of each domain --> *dom(Name) = Names*, *dom(SSN) = Social_security_numbers*, *dom(HomePhone) = Local_phone_numbers*, *dom(OfficePhone) = Local_phone_numbers* and *dom(GPA) = Grade_point_average*.

***
 - A **relational state** of a relational schema is denoted by r(R).
 - It is a **set** of **n-tuples**.
 - r = {t1,t2,t3,...tn}.
 - Each tuple is an ordered list of values <v1,v2,v3,...vn> where each value vi, 1<=i<=n, is an element of dom(Ai) or is a special **null** value.\
 &nbsp;
  - The set of all possible tuples is the cartesian product of each domain. **[dom(A1) X dom(A2)Xdom(A3)X...]**.
  - The total number of possible tuples is calculated as **[|dom(A1)|X|dom(A2)|X|dom(A3)|X...]**.
  - The total number of tuples is called the **cardinality**.


## 5.1.2 Characteristics of a Relation
### Ordering of Tuples in a Relation
 - Tuple ordering is `not a part of a relational definition`, because a relation attempts to represent facts at a logical or abstract level.
 - Many `logical orders` can be specified on a relation.
 - There is *no preference* for one logical ordering over another.
 - When a relation is implemented as a file or displayed as a table, a particular ordering maybe specified on the records of the file or the rows of the table.

### Values and Nulls in the Tuples.
 - Composite and multivalued attributes `ARE NOT ALLOWED` in the relational schema.
 - This model is sometimes called the **flat relational model**.
 - Much of the theory behind the relational model was developed with this assumption in mind, which is called the **first normal form assumption**.\
 &nbsp;
 
| Attribute | Representation |
|--|--|
| Multivalued | Separate relations |
| Composite | Their simple component attributes |

### Interpretation (Meaning) of a Relation
 - Relations may represent `facts about entities`, whereas other relations may represent `facts about relationships`.

## 5.1.3 Relational Model Notation
|Symbol| Meaning |
|--|--|
| R,Q,S | The relation name |
| r,q,s | The relation state |
| t,u,v | The tuple |
| R(A1,A2,An) | Relational schema of degree/arity n |
| R.A | An attribute can be qualified with the relation name R to which it belongs using the dot notation. |


## 5.2.2 Key Constraints and Constraints on Null Values
 - Suppose that we denote one such subset of attributes by SK;then for any distinct tuples t1 and t2 in a relational state r of R, we have the constraint that:

 ![enter image description here](https://lh3.googleusercontent.com/gYrZg2TBhIHDjLqsDGu5MP8Y7R83_Xx4uAIZSsyFqzpPjVRSTylT_fTRLNz39XtwHDG-QYpqqufS)\
 &nbsp;
  - **Superkey SK** --> specifies the *`uniqueness constraint`* that no distinct tuples in any state r of R can have the same the value for SK.
  - **Key K** --> a super key with the additional property that removing an attribute from K leaves a set of attributes K' that is not a superkey anymore.
  - Another constraint on attributes specifies whether null values are or are not permitted.

## 5.2.3 Relational Databases and Relational Database Schemas
 - A relational database schema **S(R1,R2,Rn)** relates different relational schemas; **S = {R1,R2,R3,..Rn}**.
 - A relational database schema is also a set of **integrity constraints IC**.
 - A relational database state **s(S)/DB** is a set of relation states; DB = {r1,r2,...rn} such that each ri is a relational state of Ri and such that ri relational states satisfy the integrity constraints.
 - **Valid state** --> a relational database state that obeys all the integrity constraints.
 - **Invalid state** --> a relational database state that doesn't obey all the integrity constraints.
![enter image description here](https://lh3.googleusercontent.com/i53c1hofJgvPf5gT_8PyCUByhzIvnVYjloxH4mxx64I78VcJ8svmZwlOP8iD1VT1R_AGX--oI6UZ)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Pc3UDNGUUPWBKYuNIDsPWc498MyjEGG5sKC2HSfBWwrcRHYu20xi7YyO77IPUYfr1ISLTi4jthwS)\
&nbsp;
## 5.2.4 Entity Integrity, Referential Integrity, and Foreign Keys
 - **Entity Integrity Constraint** --> states that `no primary key can be null` because the primary key value is used to identify individual tuples in a relation.
 - `Key constraints` and `entity integrity constraint` --> are specified for individual relations.
 - **Referential Integrity constraint** --> is specified between two relations and states that a tuple in one relation that refers to another relation must refer to an `EXISTING TUPLE` in that relation.
 - **Foreign key FK** --> a set of attributes in a relational schema R1 that `references` the relational schema R2 if it obeys the following:
   - The attributes in FK have the same domain as the attributes in the primary key PK in the relational schema R2.
   - A value of FK in a tuple t1 of the current state r1(R1) either occurs as a value of PK for some tuple t2 in the current state r2(R2) or is **null**.
   - R1 is called **referencing relation**.
   - R2 is called the **referenced relation**.
   - If these conditions hold, a referential integrity constraint from R1 to R2 is said to hold.
   - A foreign key can *refer to its own relation*.
   - We can *diagrammatically display referntial integrity constraints* by drawing a directed arc from each foreign key to the relation it references. For clarity, the arrowhead may point to the primary key of the referenced relation.

![enter image description here](https://lh3.googleusercontent.com/czMDHCLJLD44nCRvixw3kmNOci0E-TarM9_Rdm0az1lW5KDfHDRt99VzpPGlstzLQmmRk8WiUOFP)