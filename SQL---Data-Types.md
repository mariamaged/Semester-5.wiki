## SQL - Data Types
### Numeric Types

#### *Exact Numerics*
##### Integer
 - Never have a fractional portion.
 - Always have a fixed amount of storage.
 
| Name | Java Equivalent | Range | Storage  |
|--|--|--|--|
| bit | - | 0 or 1 | 1 bit |
| tinyint | byte (but unsigned) | 0 to 255 | 1 byte  |
| smallint  | short | -2^{15} to 2^{15} -1 |  2 bytes |
| int | int | -2^{31} to 2^{31} -1| 4 bytes |
| bigint| long | -2^{63} to 2^{63} -1| 8 bytes |

##### Fixed Precision and Scale
 - Useful for representing the numbers exactly.

| Name| Java Equivalent  | Range |  Storage |
|--|--|--|--|
| numeric/decimal [(p[,s])] | - | -10^{38} +1 to 10^{38} -1 |  See precision table |
| smallmoney| -| -214,748.3648 to 214,748.3647 |  4 bytes |
| money|-| -922,337,203,685,477.5808 to 922,337,203,685,477.5807 |   8 bytes|

 > numeric/decimal
 - **Precision:** the `total` maximum number of digits that can be stored.
    - Default value: 18.
    - Must be from 1 to 38.
 - **Scale:** the maximum numbers of digits that can be stored after the floating point.
    - Default value: 0.
 - You must specify a precision to specify a scale.
 - Decimal and numeric are the same data type and can be used `interchangeably`.
 - If you insert a value that exceeds the precision, an **Arithmetic overflow** happens.
 
|Precision| Storage Bytes |
|--|--|
| 1-9 | 5 |
| 10-19  | 9 |
| 20-28  | 13 |
| 29-38  | 17 |

>smallmoney/money 

- They are called `monetary` because they are intended specifically for `accounting` and `monetary data` and always have a `fixed scale of 4`.
 ***
 
#### *Approximate Numerics*
 - If you need to handle `very large numbers`, or numbers with an `indeterminate number of digits after the decimal place`, these may be your best option.

|Name| Java Equivalent  | Range  | Storage  |
|--|--|--|--|
| float(n) |  - | -1.79E+308 to -2.23E-308, 0 and 2.23E-308 to 1.79E+308 | See precision table |
| real |  -  | -3.40E + 38 to -1.18E - 38, 0 and 1.18E - 38 to 3.40E + 38 | 4 bytes |

|n| Storage |
|--|--|
| 24 | 4 bytes  |
| 53 | 8 bytes |
 - Default value for n is **53**.
***
### Date and Time
 - **All SQL Servers** --> 
 
| Type  |  Time Range |  Accuracy | Storage Bytes  |
|---|---|---|---|
| datetime  |   From January 1, 1753 to December 31,9999| 3.33 milliseconds  | 8 bytes  |
| smalldatetime  | From January 1, 1900 to June 6, 2079   | 1 minute  | 4 bytes  |
- **SQL Servers after after SQL Server 2012** -->

| Type  | Time Range  |  Accuracy | Storage Bytes  |
|---|---|---|---|
|  date |  Stores a date only. From January 1, 0001 to December 31, 9999| -  | 3 bytes  |
| time  |  Stores time only. |  100 nanoseconds |  3-5 bytes |
|  datetime2 | From January 1, 0001 to December 31, 9999  |  100 nanoseconds |  6-8 bytes |
|  datetimeoffset | The same as datetime2 with the addition of a time-zone offset  |   -  |  8-10 bytes |
***
 ### Character Strings
|  Type |  Maximum Number of Characters | Storage Bytes  |
|---|---|---|
| char(n)  |  8000 characters |  n bytes |
| varchar(n)  | 8000 characters  |  (2+number of chars) bytes |
|  varchar(max) |  1,073,741,824 chacters|  (2+number of chars) bytes |
|  text |  2 GB of text data|  (4+number of chars) bytes |
***
### Unicode Character Strings
 - nchar
 - nvarchar
 - ntext

****
### Binary Strings
 - binary
 - varbinary
 - image

***
### Other Types
 - cursor
 - **timestamp**
 - hierarchyid
 - uniqueidentifier
 - sql_variant
 - xml
 - **table**
 - Spatial Types
 