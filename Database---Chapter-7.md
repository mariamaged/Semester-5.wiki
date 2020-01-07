# Database - Chapter 7
## 7.1.1 ER-to-Relational Mapping Algorithm
### Step 1: Mapping of Regular Entity Types
1. For each regular (strong) entity type E in the ER schema, create a relation R that includes all the `simple attributes` of E.
2. Include only the `simple component attributes` of a `composite attribute`.
3. Choose` one of the key attributes of E` as primary key of R.
    - If the chosen key of E is composite, the set of simple attributes that form it will together form the primary key of R.
    - If multiple keys were identified for E during the conceptual design, the information describing the attributes that form each additional key is kept in order to specify `secondary (unique)` keys of relation R. 

|EER diagram| Relational schema |
|--|--|
| ![enter image description here](https://lh3.googleusercontent.com/o-AD1q3oSdKW1Vbf38-6WzJPop2glcW0cQXRr00_F3kENbNwj6u8UADgjV8_kDR2H6FxWPXUipNI) | ![enter image description here](https://lh3.googleusercontent.com/H2CtUBujIENfiUDa_TG3-suwIgfPHlAmEJdtHo2FxTDEoqJ1f5wPtDHsIAd9EEpR3URVm7Jwod1z) |
| ![enter image description here](https://lh3.googleusercontent.com/5ul60qcxg0xG6QCT2EH0O-Jqy9S8YWclQWG5YgA6Nwc9MLxMAuAu2YLdKPmEtprCi_a9DADGNRCc) | ![enter image description here](https://lh3.googleusercontent.com/7qsbLCXIDLFpS6D2IN6KQfKlZVDlQADZ_u_g5InjOkVydWmWu1y7PSCWBzUEYuI4j6X_RD71-_Mn) |
| ![enter image description here](https://lh3.googleusercontent.com/Lp6-G2C2Gowvf4-6Y-ez7U8UB37iDEow61t95jAWz_uOgTl3dpfXh6nxdOIfiHFVJT90Aj33QEMS) |![enter image description here](https://lh3.googleusercontent.com/9iqm7xEyrWmXhbJTJefobvEyjf5tajfRXwx4EJZEcBB0U5YfkCE4SBl_pmmim-fFWFl0bOzyGA4A)  |

### Step 2: Mapping of Weak Entity Types
1. For each weak entity W in the ER schema with owner entity type E, create a relation R and include all the simple attributes of W as attributes of R.
2.  Include only the `simple component attributes` of a `composite attribute`.
3. Include as foreign key attributes the primary key attributes of the owner entity types.
4. The primary key of R is a combination of the primary keys of the owner entity types and the partial key of the weak entity type.

|EER diagram| Relational Schema |
|--|--|
| ![enter image description here](https://lh3.googleusercontent.com/oFRYMEfEVFTmU5CqtWJlsBKh7KReta_UyopUiRDsVtQ0Es0SCQ7E3kvOlRPFB5Nrpe-vxU_dq2gD) | ![enter image description here](https://lh3.googleusercontent.com/E87jC5kdoUZ848LdpRI7FYR6L9Z8H-a8ZyugiqIGvwyb950fjUUNvSMVl4OG2FB0HIV9qpsBsUO1)|

### Step 6: Mapping of Multivalued Attributes
1. For each multivalued attribute A, `create a new relation A`.
2. Include this multivalued attribute A `as an attribute in this new relation`.
3. Include as foreign key attributes the primary key attributes of the original relation.
5. The primary key of this new relation is the combination of both these attributes.

| EER diagram | Relational Schema |
|--|--|
| ![enter image description here](https://lh3.googleusercontent.com/AQPGrUBJW4tVLvSvAEakfVQJOBrGyrAJB97Gw6rz-4c-j7rSD-y987B8f_JyZ6cRcxpLYzaRAtVZ) | ![enter image description here](https://lh3.googleusercontent.com/ROW1k1mwedu7eOMp2IarwKuJPhaFWq_G2v7Ch0nlHrJ3fEz9wCH0vV5ViW1TRs2R0J3_9QzrAskg) |

### Step 3: Mapping of Binary 1:1 Relationship Types
1. ***Foreign-key approach:***
 - Choose the entity type that has total participation in the relationship (to avoid multiple null values).
 - Add to it the primary key of the other entity type as a foreign key.
 - Add to it the relationship's attributes.

| Relationship | Cardinality | EER diagram |  Relational Schema | 
|--|--|--|--|
|Department:Employee  | Only One:0 or 1 | ![enter image description here](https://lh3.googleusercontent.com/Thb__R_n4-PFS1Dpf1DxLXBJtPlDUuaogzAyBbmYAE6AFnGKp1H51eSGYARrfvNVIAj36yCsNmlI) |  ![enter image description here](https://lh3.googleusercontent.com/8P54L2OajOkqR8kkRlFqmy9dDzv-p5tDdHCfIJ0WftcpW7OsxBsAKaGkxE4K-8AAVTaWR4IgWv9X) | 

2. ***Merged relation option:***
 - Appropriate when both participants are total.
 - Add the attributes of the first entity types, the attributes of the second entity type and the relationship attributes.
 - Choose the first entity type or the second entity type's primary key as the primary key of the new relation.

3. ***Cross-reference or relationship relation option***
 - The third alternative is to `set up a third relation R` for the purpose of cross-referencing `the primary keys` of the two relations S and T representing the entity types. 
 - The relation R is called a **relationship relation**, (or sometimes a **lookup table**), because each tuple in R represents a relationship instance that relates one tuple from S with one tuple of T.
 - Add to it the primary keys of the two entity types as foreign keys and the primary key would be the primary key of the totally participating entity type because it would never be null.

### Step 4: Mapping of Binary 1 :N Relationship Types
 - Choose the entity type on the side of the N and not the entity type that occurs N times.
 - Add to it the primary key of the other entity type as a foreign key.
 - Include all the simple attributes of the relationship type.



