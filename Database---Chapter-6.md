# Database - Chapter 6
 - A `sequence` of `relational algebra operations` forms a `relational algebra expression` whose `result` will also be a `relation` that represents the result of a **database query**/**retrieval request**.
 
 ## 6.1.1 The SELECT operation
  - To *select* a *subset* of the *tuples* from a relation that `satisfy a selection operation`.
  - One can consider the select operation to a `filter` that keeps only these tuples that satisfy a qualifying condition.
  - The form of the selection operation:

![enter image description here](https://lh3.googleusercontent.com/t_k5NpRzw9ik0jCzmebyXWwKxl3v4IiGRqbeFA1lfkZLr5blFOMawtiaAHdmiqUU3EY1civSe-X2)\
&nbsp;
 - The form of the selection condition:

 ![enter image description here](https://lh3.googleusercontent.com/1y0fhI2AcZbZgtjoUG0wv0_Tw-aVjy-MZe2BnZnrEbyWjk5wKIlHZoLfQHopiCz1imt8m8E81MdZ)\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/ZBtscgAkuK9uBtgsUQ9wAEQDtRVs-aMXffYOAqlGR2UvuJZzZz_fAdEfL6Ygl3Kbc-jsx8Llu_dK)\
 &nbsp;
 - The form of the condition operator:

 ![enter image description here](https://lh3.googleusercontent.com/K62G9lWjq3E_ugoD9gk57K3_yj7zDVDqRkP5TRlodoNBT87pGQDsFGtf7EzIQIrEPYkDsV2CE6Bm)\
 &nbsp;
  - Only attributes with domains of `ordered values`, like numeric/date/string domains can have the conditional operator >,>=,<,<=. \
  &nbsp;
  - The SELECT operator is an **unary operator** (applied to a single relation).
  - The **degree/arity** of the relation resulting from a select operation is the same as the degree of R.
  - The **cardinality** of the relation resulting from a select operation is always equal to or less than the cardinality of R.
   - The select operation is **commutative**.
   - We can combine a **cascade** of select operations into a single select operation with a conjuctive AND.
