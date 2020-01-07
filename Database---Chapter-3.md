## Database Chapter 3
 - **Entity-Relationship model** --> a `high-level`, `conceptual` `data` model.
 - **ER diagrams** --> diagrammatic notation associated with the ER model.\
&nbsp;
 - **Object Modelling Methodologies** --> such as `Universal Modeling Languages (UML)` are used in `engineering` and `software design` to specify `detailed design` of `software modules` and their `interactions` using different types of `diagrams`.

### 3.1 Using High-Level Conceptual Data Models For Database Design

***1. REQUIREMENTS COLLECTION AND ANALYSIS*** -->
 -  Database designers interview prospective database users to understand and document their *data requirements*  in a concisely written set of *user's requirements*.
 - *Functional requirements* of the application is user-defined operations (or transactions) that will be applied to the database, including both retrievals and updates.

***2. CONCEPTUAL DESIGN*** --> 
 - Creating a *conceptual schema* of the design using a high-level conceptual data model.

***3. LOGICAL DESIGN/ DATA MODEL MAPPING*** -->
 - The *conceptual schema* is transformed from the high-level conceptual data model to implementation data model.

***4. PHYSICAL DESIGN*** -->
 - The internal `storage structures`, `indexes`, `access paths`, and `file organizations` for the database files are specified.

### 3.3.1 Entity and Attributes
 - **Entity** --> the `basic object` that the ER model represents, which is a `thing` in the real world with an `independent existence (physical or conceptual)`.
 - **Attributes** --> the particular properties that describes the entity.

#### Types of Attributes
1. Simple (Atomic) vs Composite.
 - `Simple attributes` are attributes that are not divisible.
 - `Composite attributes` are attributes that can be divided into smaller subparts, which represent more basic attributes with independent meaning.
 - Composite attribute can form a `hierarchy`.
 - The value of composite attributes is the `concatenation` of the values of its constituent simple attributes.
 - Composite attributes are useful to model situations in which a user sometimes refers to the composite attribute as a `unit` but at other times refers specifically to its `components` .\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/SRKgq6nXkJrNlnNsrDHI-P_whW2ETC9kM1nvDKkdcijOCnpvSK8GLRUb1CNzmvHJMPor7mJA6k9e)\
 &nbsp;
 2. Single-Valued vs Multi-valued.
 - Singled-Valued attributes have a `single value` for a particular entity.
 - Multi-Valued attributes can have different `number of values` for `different entities`.
 - Multi-valued attributes may have `lower and upper bounds` to constrain the number of values allowed for each individual entity.

3. Stored vs Derived.
 - Derived attributes, such as **age** are not stored (no data entry), and their values can be derived from other `related attributes`, in this case **birthDate**.
 - Some attribute values can be derived from `related entities`. For example, **NumOfEmployees** value of a department can be derived by counting the number of employees working at that department.

4. Complex Attributes
 - Multi-valued attributes can be placed inside brackets {}.
 - Composite attributes can have their constituents placed inside parenthesis ().\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/IU865-fy0iSKYM0BBKCxqy2d714pVfQVjg56W0o1LRa1gYcydx39fkOQ8jHw4kV3dxn3eSxDZuTE)\
&nbsp;
5. Key Attributes
 - A **Super Key** is the attribute (or group of attributes) that serve to uniquely identify each entity occurrence.
 - A **Compound Key** is a a super key which has more than one attribute.
 - A **Candidate Key** is a super key in which no proper subset of it is a super key itself.
 - A **Primary Key** is the candidate key actually chosen.

### 3.3.3 Entity Sets/ Values and Value Sets
 - **Entity Sets** --> 
     - The `collection` of all `entries` of a `particular entity type` in the database at any point of time.
     - The **extension** of the entity type.
     - It has the **same name** as the entity type.

 - **Values** --> A particular entity will have a value for each of its attributes.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/DcuYgLHnHS1RKLl7ln8SjYwKT9WP1dZu2gmz7DUnlE-nnqN3hwFU628evSYl2kjlgSeIyStxSN_o)
 -  NULL
    - Can be a value for attributes.
     - Cases:
        1. No value `applicable` for that attribute.
        2. No value `known` for that attribute.
        - Value exists but is unknown to us currently, like Height.
        - We are not certain that the value exists, like Home Number.     
        
 - **Value Sets/ Domain** --> 
     - Each simple attribute is associated with a set of values which it can choose from.
     - Mathematically, an `entity type E` with an `attribute A` whose `value set is V`  can be defined as a function from E to the power set P(V) of V: \
 &nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A:&space;E&space;->&space;P(V)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A:&space;E&space;->&space;P(V)" title="\large A: E -> P(V)" /></a>\
&nbsp;
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A(e)&space;\in&space;P(V)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A(e)&space;\in&space;P(V)" title="\large A(e) \in P(V)" /></a>



|Type | A(e) |
|--|--|
| NULL | Empty Set (<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\emptyset" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\emptyset" title="\large \emptyset" /></a>) |
|  Single-Valued  |  Singleton Set |
|  Multi-Valued  | No Constraint  |
|  Composite   |  <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A(e)&space;\in&space;P(V)&space;=&space;P(V1)&space;X&space;P(v2)&space;X&space;P(V3)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A(e)&space;\in&space;P(V)&space;=&space;P(V1)&space;X&space;P(v2)&space;X&space;P(V3)" title="\large A(e) \in P(V) = P(V1) X P(v2) X P(V3)" /></a> |

### 3.4.1 Relationship Types, Sets And Instances
 - The `Relationship type` and `Relationship set` are both mathematically referred to as `R`.
 - `Relatioship Set`  is a set of of `Relationship Instances`.
 - Each relationship instance, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r\subscript{i}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r\subscript{i}" title="r\subscript{i}" /></a> , associates n individual entities (e1,e2,e3,e4,..,en), where each <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;e\subscript{j}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;e\subscript{j}" title="e\subscript{j}" /></a> from  <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r\subscript{i}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r\subscript{i}" title="r\subscript{i}" /></a> is a member of entity type <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;E\subscript{j}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;E\subscript{j}" title="E\subscript{j}" /></a>, where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;1<=j<=n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;1<=j<=n" title="1<=j<=n" /></a>.
 - Thus, the relationship type is the subset of the Cartesian product of E1,E2,..En.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/QC_fhyJkwZETG6J4Y5HJwsmyM6yna1MvOirDoN9YlVWKOi7dNOhE6a0FDz-Ui4zhXkBVrZC513h8)\
&nbsp;
### 3.4.2 Relationship Degree, Role Names, and Recursive Relationships
 - **Degree of Relationship Type** --> Number of entity types that are involved in the relationship.
      -  `Binary`: 2 entity types involved.
      - `Ternary`: 3 entity types involved.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/Ut5PGVMUg6-5oNWRBquzOGu_Lqp_I8-nFG_70jH4vixHko9Y1ZkCAkwttdKbt_zMO9bWNQamaEFP)\
 &nbsp;
  - **Relationships as attributes**
 
| Entity Type Chosen | Attribute Added |  Value A(e) for the attribute |
|--|--|--|
| Employee | Department | `Entity Set` for the `Entity Type Department`|
| Department  | Employees | `Power Set` of the `Entity Type Employee` |

 - Only one option is chosen.
 - If the two options are chosen, they are constrained to be `inverses of each others`.\
 &nbsp;
 - **Role Names and Recursive Relationships** -->
 - If the same entity type participates twice, then this is a recursive relationship.
 - In this case, each entity must have a `specific role name` that distinguishes it from the the other entity.
 - For example, *`supervisor`* and *`supervise or subordinate`*.\
&nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/-7We3v1FpJzEHi9owijCaNbCQddSOVrkVQ8v3i0-GxCxaR8vu6sGzpsUubbCYcsrLTiaQ3IDqXv2)


### 3.4.3 Constraints on Relationships
 - **Cardinality Ratios for Binary Relationships**
 
|Ratio| Meaning | Visual Representation |
|--|--|--|
| 1:1 | 1 instance of the first entity can be seen and one instance of the second entity can be seen | ![enter image description here](https://lh3.googleusercontent.com/_UuS3m2wQVVeqJif5wGd-QX6wtdMnFGJTp_uS3lH8L2sMWzroG7xtXkGLYHsNutPPTNQP48TNt7u) |
| 1:N | 1 instance of the first entity can be seen and many instance of the second entity can be seen  | ![enter image description here](https://lh3.googleusercontent.com/lDP9MyB6AuE7KUw65uXZC8OLrC03ep06oDGFZNKmtNA4mj0mS3dcj_sBlaSIBthld3gu93qVl5MN) |
| N:1 | Many instances of the first entity can be seen and one instance of the second entity can be seen |
| M:N | Many instances of the first entity can be seen and many instances of the second entity can be seen | ![enter image description here](https://lh3.googleusercontent.com/Sp3KQ2IcZcH5GOYrp-aI_H-Ku2Rh5UoX9Vu0lGr-WNwdfOlw_Fh9qoWTrQr41xFFMBH_eo4iIzTA) |\

&nbsp;
 - **Participation Constraints and Existence Dependencies**
    -  `Total Participation/existence dependency`: all entities in the Entity Set of the Entity Type contribute in the relationship.
    - `Partial Participation`: not all entities in the Entity Set of the Entity Type contribute in the relationship.

### Attributes of a Relationship Type
 - Relationship Types can have attributes, such like Entity types have attributes.
 - Each relationship instance has a value for this attributes.
 - **WORKS_FOR** relationship type can have attribute **HOURS**.
 - **MANAGES** relationship can have attribute **STARTDATE**.


|Relationship Cardinality | Migration Action |
|--|--|
| 1:1 | Only one instance of each entity participates in the relationship from both Entity types and thus there would be no conflicting values, thus the attribute can `migrated` to `any` of the participating Entity Types. |
| 1:N | Only one instance of the first entity participates in the relationship while many instances of the second entity participates, thus the attribute can `migrated` to the `first Entity Type`.|

### Weak Entity Types
 - Weak Entity Types do not have `key attributes` of their own.
 - `Entities` belonging to a `weak entity type` are identified by being related to  `specific entities` from from `another entity type` in combination with `one of their attribute values`.\
 &nbsp;
 - We call this other entity type the **identifying/owner** entity type.
 - We call the relationship type that relates a weak entity type to its identifying/owner type the **identifying** relationship of the weak entity type.\
 &nbsp;
 - The **identifying** relationship has a total participation constraint for the weak entity type, since its existence depends on the other entity.
 - Not all total participation constraints dictate that the entity is a weak entity if it does have a key of its own.
