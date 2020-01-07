# Database Chapter 4
## 4.1 SUBCLASSES, SUPERCLASSES, AND INHERITANCE
![enter image description here](https://lh3.googleusercontent.com/5YSCpnAgNeV4ixy8GGaoQR2WdtTib-No1LiSAEYeo6aDZravCO_8scOZtTItX-uP8GTorDB-YqBR)
 - In many cases an entity type has numerous `subgroupings` of its entities that are `meaningful` and need to be `represented explicitly` because of their `significance` to the database application.
 - The `set of entities` in each of the `latter groupings` is a `subset` of the `entities` that belong to the EMPLOYEE entity set, meaning that every entity that is a member of one of these subgroupings is `also an employee`.\
 &nbsp;
 - Each of these subgroupings --> a **subclass** of the EMPLOYEE entity type.
 - The EMPLOYEE entity type --> the **superclass** for each of these subclasses.\
 &nbsp;
  - Notice that a member entity of the subclass represents the `same real-world entity` as some member of the superclass.
  - It is `not necessary` that every entity in a superclass be a member of some subclass.\
  &nbsp;
>  We say that an entity that is a member of a subclass `inherits` all the` attributes` of the entity as a member of the superclass. The entity also `inherits` all the `relationships` in which the superclass participates.

> Subclasses can have `specific attributes` (or `local attributes`) of the subclass.
 - For example, the entities that are members of the EMPLOYEE entity type may be grouped further into:
    - SECRETARY
    - ENGINEER
    - MANAGER
    - TECHNICIAN
    - SALARIED_EMPLOYEE
    - HOURLY_EMPLOYEE

## 4.2 SPECIALIZATION AND GENERALIZATION
### 4.2.1 Specialization
- Based on `different distinguishing characteristics`, we may have `several specializations` of the same entity type 
- The `subclasses` that define a specialization are attached by `lines` to a `circle` that represents the specialization, which is connected to the superclass.
 - The `subset symbol` on each `line connecting a subclass to the circle` indicates the direction of the superclass/ subclass relationship.
 
| Distinguishing characteristic  | Set of subclasses  |
|--|--|
| Job type | {SECRETARY, ENGINEER, TECHNICIAN} |
| Method of pay | {SALARIED_EMPLOYEE, HOURLY_EMPLOYEE} |



![enter image description here](https://lh3.googleusercontent.com/PUysTRxNpk5PFfN3pDLa3dAzuMfbhfABaQahT7nM8fWzZjDI8yATs4asu07vJIoZiyMqExYKP-vK)

## 4.2.2 Generalization
- We can think of a `reverse process of abstraction` in which we `suppress the differences` among several entity types, `identify their common features`, and generalize them into a `single superclass` of which the original entity types are special subclasses.

![enter image description here](https://lh3.googleusercontent.com/9suXKGjjIA-CT39TzKTknOJMEF7nziXKBM52JmBEM51gRaYvPcWlk5m42jScUTFMI-DMSo_8Ng9i)

## 4.3 CONSTRAINTS AND CHARACTERISTICS OF SPECIALIZATION AND GENERALIZATION
### 4.3.1 Constraints on Specialization and Generalization

1. **Predicate-defined (or condition-defined) subclasses** -->
    -   In some specializations we can determine exactly the entities that will become members of each subclass by placing a `condition` on the `value` of `some attribute` of the `superclass`.
    - We display a predicate-defined subclass by writing the `predicate condition` next to the `line that connects the subclass to the specialization circle`.
    - If all subclasses in a specialization have their membership condition on the `same attribute` of the `superclass`, the **specialization** itself is called an **attribute-defined specialization**, and the attribute is called the **defining attribute** of the specialization.
    - We display an attribute-defined specialization by placing the `defining attribute` name next to the `arc from the circle to the superclass`.
    
![enter image description here](https://lh3.googleusercontent.com/FpHHrsWBA2j7HO58FaXFpX74zfEl0lae7T7xR2M_P50_W32KGY4-NU-tKYUrGn8_SkZprjQxY3M9)\
  &nbsp;
2. **user-defined subclasses**-->
   - When we `do not have a condition` for determining membership in a subclass.
   - Membership is specified `individually` for each entity by the `user`.

3. **disjointness constraint** --> 
    - An entity can be a member of at `MOST ONE` of the subclasses of the specialization.
    - A specialization that is attribute-defined implies the disjointness constraint if the attribute used to define the membership predicate is single-valued.
    - **overlap:** the same (real-world) entity may be a member of more than one subclass of the specialization.

4. **completeness constraint** --> 

|***Total specialization***  | ***Partial specialization***  |
|--|--|
| Every entity in the superclass must be a member of `at least one subclass` in the specialization. | Allows an entity not to belong to any of the subclasses. |
| `Double line` to connect the superclass to the circle.|`Single line` to connect the superclass to the circle.|

#### Certain insertion and deletion rules apply to specialization (and generalization)
 - Deleting an entity from a superclass implies that it is automatically deleted from all the subclasses to which it belongs.
 - Inserting an entity in a superclass implies that the entity is mandatorily inserted in all predicate-defined (or attribute-defined) subclasses for which the entity satisfies the defining predicate.
 -  Inserting an entity in a superclass of a total specialization implies that the entity is mandatorily inserted in at least one of the subclasses of the specialization.

### 4.3.2 Specialization and Generalization Hierarchies and Lattices

 - A leaf node is a class that has no subclasses of its own.

|***specialization hierarchy***| ***specialization lattice*** |
|--|--|
| each subclass has only one parent, which results in a tree structure. | `Shared subclass` is a subclass that can be a subclass in more than one class/subclass relationship, which leads to the concept of `multiple inheritence`. The existence of at least one shared subclass leads to specialization lattice.|



## 4.4 Modelling of Union Types Using Categories
> It is not uncommon that the need arises for modeling a `single superclass/subclass relationship` with `more than one superclass`, where the superclasses represent `different entity types`. 

 -  In this case, the subclass will represent a `collection of objects` that is a `subset` of the `UNION` of `distinct entity types`.
 - Hence, in this example, an entity in owner must exist in only one of its superclasses.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/oX6Fb3FPkhZ-7U5Dw97YxjCF9E6dmL-r1kPUUP7r3KwXzARiKfpCoBBGV5gbBzsADUdBnmpvL3ZX)
> A shared subclass models `multiple superclass/subclass relationships` with `more than one superclass` that are `not exactly different entity types`.

- In this case, the subclass will represent a `collection of objects` that is a `subset` of the `INTERSECTION` of its `not exactly distinct entity types`.
- Hence, in this example,  an entity in Engineering_manager must exist in all of its superclasses.
![enter image description here](https://lh3.googleusercontent.com/JACrSoCXZs0Cj3pII9XKQMAq1jqfz80jGZ-z4R7vOTNrgsqbDxGAoJ4O38PW38miCGjjuIEAVX70)

|Total Category| Partial Category |
|--|--|
|Union of ***all*** entities in its superclasses  | ***Subset*** of the union of its superclasses |
| Double Lines | Single Lines |

- If the category is ***partial***, and the the specialization is ***partial/complete***, this indicates that in the category not all trucks and cars are vehicles and in the specialization that all trucks and cars are vehicles.
- If the category is ***partial/complete***, and the specialization is ***partial***, this indicates that in the specialization a vehicle can be something else than a car and a truck; for example a motorcycle. However, in the category a vehicle cannot be something else than a car or a truck.
-    If the category is ***complete***, and the specialization is ***complete***, then they indicate the same thing.

## 4.7 RELATIONSHIP TYPES OF DEGREE HIGHER THAN Two
### Choosing between Binary and Ternary (or Higher-Degree> Relationships
| Relationship Degree | Relationship Name|Relationship Instance |Description |
|--|--|--|--|
| Ternary relationship | SUPPLY|(s,j,p) | (1) `Supplier s` who is currently supplying a (2) `Part p` to a (3)`Project j`. |
| Binary Relationship | CAN_SUPPLY |(s,p) |(2) `Supplier s` can supply (2) `Part p`. |
| Binary Relationship | USES |(j,p)  |(1) `Project j` uses (2) `Part p`.|
| Binary Relationship | SUPPLIES | (s,j) |(1) `Supplier s` supplies some part to `Project j`.|