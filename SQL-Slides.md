
# SQL Slides
> The most used "programming language" for extracting data.
- **Data Definition Language (DDL):** 
  - `Create`/ `delete`/ `modify` relations (and views).
  - Define integrity constraints (ICs).
  - `Grant`/ `provoke` privileges (security).
 - **Data Manipulation Language (DML):**
   - Update language
      - Insert/ delete/ modify tuples.
      - Interact with ICs.
   - Query language
     - Relationally complete!
     - Beyond relational algebra!

## Create Relations
#### Syntax
```sql
CREATE TABLE table_name(
column_name1 datatype,
column_name2 datatype,
column_name3 datatype,
...
);
```
#### Student Table
```sql
CREATE TABLE Student(
sid INTEGER,
sname CHAR(10),
gpa REAL
);
```
#### Course Table
```sql
CREATE TABLE Course(
cid INTEGER,
cname CHAR(10),
credit INTEGER,
teacher CHAR(10)
);
```
#### Enroll Table
```sql
CREATE TABLE Enroll(
sid INTEGER,
cid INTEGER,
grade CHAR(1)
);
```
#### Notes
 - Case sensitivity for SQL `keywords/reserved words` and `table_names, column_names` is optional.
 - The way to determine if a database or database object is case-sensitive is to check its "COLLATION" property and look for **"CI"** and **"CS"** in the result.
   - **CI**: case-insensitive.
   - **CS**: case-sensitive.
- Syntax for creating tables from another table is:
```sql
SELECT column1, column2,...
INTO newtable
IN 'another_database_name'
FROM oldtable
WHERE condition;
```
 - If do not want to copy data from the old table, choose a condition that is always false. 
 - Note that only column names and data types are copied but not constraints.
## Define Integrity Constraints
 - **Candidate Key:** possibly many, specified using `UNIQUE`.
 - **Primary Key:** unique, specified using `PRIMARY KEY`.
 
#### Student Table
```sql
CREATE TABLE Student(
sid INTEGER,
sname CHAR(10),
gpa REAL,
PRIMARY KEY(sid),
UNIQUE(sname)
);
```

#### Course Table 
```sql
CREATE TABLE Course(
cid INTEGER,
cname CHAR(10),
credit INTEGER,
teacher CHAR(10),
PRIMARY KEY(cid)
);
```

#### Enroll Table
```sql
CREATE TABLE Enroll(
sid INTEGER,
cid INTEGER,
grade CHAR(10),
PRIMARY KEY(sid,cid)
);
```
 - **Foreign Key:** a set of fields in one relation R that is used to refer to another relation S. Fields should be primary key for S.
 
 #### Student Table
 ```sql
CREATE TABLE Enroll(
sid INTEGER,
cid INTEGER,
grade CHAR(10),
PRIMARY KEY(sid),
UNIQUE(sname),
FOREIGN KEY(sid) REFERENCES Student,
FOREIGN KEY(cid) REFERENCES course
);
```
 - **Check Condition:** checks that data entered into a specific field is compatible with the condition.

#### Student Table
```sql
CREATE TABLE Student(
sid INTEGER,
sname CHAR(10),
gpa REAL,
PRIMARY KEY(sid),
UNIQUE(sname),
CHECK(gpa> 5.0)
);
```
 - **Not Null condition:** checks that data entered is not a null value.
#### Student Table
```sql
CREATE STUDENT(
sid INETEGR,
sname CHAR(10) NOT NULL,
gpa REAL,
PRIMARY KEY(sid),
UNIQUE(sname),
CHECK(gpa>5.0)
);
```
 - **Default Condition:** gives a default for the field in case there was no value entered.

#### Student Table
```sql
CREATE TABLE Student(
sid INTEGER,
sname CHAR(10) NOT NULL DEFAULT('amira'),
gpa REAL,
PRIMARY KEY(sid),
UNIQUE(sname),
CHECK(gpa>5.0)
);
```
 - Constraints may be given **constraint name** using the `CONSTRAINT` keyword.
#### Student Table
```sql
CREATE TABLE Student(
sid INTEGER,
sname CHAR(10) NOT NULL DEFAULT('amira'),
gpa REAL,
CONSTRAINT Student_primary_key1
PRIMARY KEY(sid),
UNIQUE(sname),
CHECK(gpa>5.0)
);
```
## Null values
> Attribute values in a tuple are sometimes `unknown` or `inapplicable`, thus the special keyword `NULL`  is used.
 - Primary keys cannot have null values.
 - Foreign keys can have null values.
 - Arithmetic operations all return null if one of their operands is null.
 - String concatenation that involves one or more null values returns null.\
&nbsp;
 - Three values logic:
    - Comparison operations--> 3 < null - `unknown`.
    - Logic connectives:

| operand 1 | operand 2 | operation  |result  |
|--|--|--|--|
| FALSE  | UNKNOWN | AND   | FALSE |
|TRUE | UNKNOWN |  AND | UNKNOWN  |
| TRUE |  UNKNOWN|  OR  | TRUE  |
| FALSE | UNKNOWN | OR  | UNKNOWN  |

## Enforcing Referential Integrity
- **Deletion/ update strategies:** to delete a student tuple ->
1. **`CASCADE`** -> also delete all enroll tuples related to it.
2. **`NO ACTION`** -> reject the deletion.
3. **`SET NULL/DEFAULT`** -> set sid in enroll tuples related to it to null or default value.
#### Enroll Table
```sql
CREATE TABLE Enroll(
sid INTEGER,
cid INTEGER,
grade CHAR(10),
PRIMARY KEY(sid,cid),
FOREIGN KEY(sid) REFERENCES Student ON DELETE CASCADE,
FOREIGN KEY(cid) REFERENCES Course ON DELETE CASCADE ON UPDATE SET DEFAULT,
);
```
## Inserting New Tuples
 - **Single Tuple Insertion:** order is not important at all as long as the value complies with the datatype of the corresponding attribute.
```sql
INSERT INTO Student(sid, sname, gpa)
VALUES(1, 'Dina',1.0);
INSERT INTO Student(sid, sname, gpa)
VALUES(2, 'Ahmed', 2.3),
INSERT INTO Student(sid, sname, gpa)
VALUES(3, 'Maria', 0.7)
```
 - You can remove the attributes specified and insert values for all the columns but in the same order as they are in the table and if there is an identity key, you shouldn't enter it this way.
```sql
INSERT INTO Student
VALUES(4, 'Maged', 1.2)
```
## Data Alteration
### UPDATE
```sql
UPDATE table_name
SET column1 = value1, column2 = value,...
WHERE condition;
```
### DELETE
```sql
-- 1
DELETE FROM table_name
WHERE condition;

-- 2
DELETE FROM table_name;
```
### ALTER TABLE
```sql
-- 1
ALTER TABLE table_name
ADD column_name1 datatype,
    column_name2 datatype,
    ....;
-- 2
ALTER TABLE table_name
DROP COLUMN column_name;

-- 3
ALTER TABLE table_name
ALTER COLUMN column_name datatype;

-- 4 
ALTER TABLE table_name
ADD CONSTRAINT constraint_name constraint_description;

-- 5
ALTER TABLE table_name
DROP CONSTRAINT constraint_name;
```  
## Basic Syntax of SQL Queries
```sql
SELECT[DISTINCT] attribute-list
FROM relation-list
WHERE condition;
```
 - **Relation-list:** is a list of `relation names`, possibly with a `range variable` after some name .
 - **Attribute-list:** is a list of some of the attributes of the relations in the relation-list. You may rename the attributes.
 - **Condition:**
    - Comparison:
       -  Attribute op Constant.
       -  Attribute op Attribute.
     - Op: <,>,<=,>=,=,<>.
     - Boolean connectives: `AND`, `OR`, `NOT`.
     - Other conditions: 
       1. `like/ not like` performs pattern matching in string data.
           - `%` one or more characters. 
           - `_` one character.
       2. `between/ not between`.
       3. `in / not in`.
 - **Distinct:** is an optional keyword indicating that the answer should not contain duplicates.

## Cross Product
```sql
SELECT *
FROM Student, Enroll;
```
![enter image description here](https://lh3.googleusercontent.com/kT0GFPmh0kne06eEViF-27jN0WntSxlVBuWWrJPLhRH6vRw2EuYwYmLRk2jgvPgaeQ6I820FSGU0)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/56vnmQbfc_8lIiYA0K9u0An01ebGaUN02jgYIJ3GxVjfS0dnovBQ763XKsvR8AYWSbT5GFUjIBew)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/7TvYiRSyEqcDLoivciLVUURPuOcBHIgRyqJg8UqYzSfo1cxvaAeCE_cRtMOp4IF7h7bz4AzURDkZ)

## Joins
 - SQL sever supports **conditional join**.
 - There are no explicit **natural join** in sql server.
 - To do natural join, you have to explicitly **list all the equality conditions**.\
 &nbsp;
 - **Query 1:** find the `names` of students who are taking `Database`.
```sql
SELECT sname
FROM Student, Enroll
WHERE Student.sid  = Enroll.sid AND cid  = 501;
```
 - Using range variables:
```sql
SELECT S.sname
FROM Student S, Enroll E
WHERE S.sid = E.sid AND E.cid = 501;
```
 - **Query 2:** find the `names` of students who `do not have the highest gpa`.
 - Using range variables:
```sql
SELECT DISTINCT S1.sname
FROM Student S1, Student S2
WHERE S2.gpa < S1.gpa;
```
 - **Query 3:** find the `names` of students who are taking a course taught be `doctor Slim`.
```sql
SELECT S.name
FROM Student S, Enroll E, Course C
WHERE S.sid = E.sid AND E.cid = C.cid AND C.teacher = 'Slim';
```
## Union Compatibility
 - In order to output the union of a set of tuples, the arity has to be the same and the corresponding datatypes should be compatible.
 - **Query 4:** find the `ids` of students who are taking a course `taught by Slim` OR a course `taught by Haytham`.
 - Example of `false` query:
```sql
SELECT S.sid
FROM Student S, Enroll E, Course C
WHERE S.sid = E.sid AND E.cid = Course.cid AND C.teacher = 'Slim'
UNION 
SELECT S.sname
FROM Student S, Enroll E, Course C
WHERE S.sid = E.sid AND E.cid = C.cid AND C.teacher = 'Haytham'
```
 - Correct query
 ```sql
SELECT S.sid
FROM Student S, Enroll E, Course C
WHERE S.sid = E.sid AND E.cid = C.cid AND C.teacher = 'Slim'
UNION
SELECT S.sid
FROM Student S, Enroll E, Course C
WHERE S.sid = E.sid AND E.cid = C.cid AND C.teacher = 'Haythem';
```
## Intersection Compatibility
 - Same as union compatibility.
 - **Query 5:** find the `ids` of students who are taking a course `taught by Slim` AND a course `taught by Haytham`.
```sql
SELECT S.sid
FROM Student S, Enroll E, Course C
WHERE S.sid = E.sid AND E.cid = C.cid AND C.teacher = 'Slim'
INTERSECT
SELECT S.sid
FROM Student S, Enroll E, Course C
WHERE S.sid = E.sid AND E.cid = C.cid AND C.teacher = 'Haytham';
```
## Set Difference
 - **Query 6:** find the `ids` of students who are `not taking databases`.
```sql
SELECT S.sid
FROM Student S
EXCEPT -- DIFFERENCE/ MINUS
SELECT E.sid
FROM Enroll E
WHERE E.cid = 501;
```
## Nested Queries - Intersection
 - Another way to do query 5 using **subqueries**:
```sql
SELECT S.sid
FROM Student S, Enroll E, Course C
WHERE S.sid = E.sid AND E.cid = C.cid AND C.teacher = 'Slim' AND S.sid IN 
(
SELECT S.sid
FROM Student S2, Enroll E2, Course C2
WHERE S2.sid = E2.sid AND E2.cid = C2.cid AND C2.teacher = 'Haytham'
);
```
## Nested Queries - Difference 
- Another way to do query 6 using **subqueries**:
```sql
SELECT S.sid
FROM Student S
WHERE S.sid NOT IN(
SELECT E.sid
FROM Enroll E
WHERE E.cid = 501
);
```
## Nested Queries - Correlation (Exist, Not Exists)
 - Another way to do query 5 using **subqueries**:
```sql
SELECT S.sid
FROM Student S, Enroll E, Course C
WHERE S.sid = E.sid AND E.cid = C.cid AND C.teacher = 'Slim' AND 
EXISTS(
SELECT S2.sid
FROM Student S2, Enroll E2, Course C2
WHERE S2.sid = E2.sid AND E2.cid = C2.cid AND C2.teacher = 'Haytham' AND S2.sid = S.sid)
);
```

## Set Comparison Operations
 - op ANY, op ALL, where op is >,<,>=,<=,=,<>.
 - **ANY:** there exists some, `existential`.
 - **ALL:** for all (every), `universal`.
 - **Query 7**: find the `names` of students whose `GPA are higher` than that of some `student called Ahmed`.
```sql
SELECT S.sname
FROM Student S
WHERE S.gpa > ANY(
SELECT S2.gpa
FROM Student S2
WHERE S2.sname = 'Ahmed'
);
```
## Division  - Universal Quantification 
 - **Query 8**: find the `names` of students who are `taking all courses`.
 - First, it selects all course IDS.
 - Then, it selects all course IDS taken by the current student.
 - Then, it differences the two sets.
 - If the set is empty, then the student takes all courses.
 - The NOT EXISTS return true, and the current student tuple is chosen, and his name is shown.
```sql
SELECT S.sname
FROM Student S
WHERE NOT EXISTS (
SELECT C.cid
FROM Course C
EXCEPT
SELECT E.cid
FROM Enroll E
WHERE E.sid = S.sid);
```
## Using Expressions As Relation Names
 - Temporary relations that do not exist in the database can be given names using the `AS` keyword.
 - **Query 9**: find the `names` of students who are `taking databases`.
```sql
SELECT S.sname
FROM Student S, 
(SELECT E.sid FROM Enroll E WHERE E.cid = 501) AS TEMP
WHERE S.sid = TEMP.sid
```
 - Attributes can be named as well using the `AS` keyword.
 ```sql
SELECT S.sname AS name
FROM Student S, 
(SELECT E.sid FROM Enroll E WHERE E.cid = 501) AS TEMP
WHERE S.sid = TEMP.sid
```
## Aggregate functions
 - A is an attribute.
 - COUNT(*) treats null values like other values.
 - COUNT([DISTINCT](A)) , SUM([DISTINCT](A))  and AVG([DISTINCT](A)), MIN(A), MAX(A) discard null values.
```sql
COUNT(*), COUNT([DISTINCT] (A)).
SUM([DISTINCT](A)).
AVG([DISTINCT](A)).
MAX(A), MIN(A).
```
 - **Examples:**
 ```sql
SELECT COUNT(*)
FROM Student S
```
```sql
SELECT MAX(S.gpa)
FROM Student S
```
```sql

SELECT AVG(S.gpa)
FROM Student S
```
 - **Non-algebric operators**:
 - **Query 10**: find the number of students with distinct names who are taking databases.
```sql
SELECT COUNT(DISTINCT(S.sname))
FROM Student S, Enroll E
WHERE S.sid = E.sid AND E.cid = 501
```
 - **Query 11**: find the `name` and `GPA` of the student(s) with the `highest GPA`.
```sql
SELECT S.sname, S.gpa 
FROM Student S
WHERE S.gpa = 
(SELECT MAX (S2.gpa)
FROM Student S2);
```
 - **Query 12**: find the `names` of students who are `older` than the `oldest student` with a `gpa of 1.0`.
 - Using *aggregate functions*:
```sql
SELECT S.sname
FROM Student S
WHERE S.age > 
(SELECT MAX(S2.age))
FROM Student S2
WHERE S2.gpa = 1.0);
```
 - Using *All*:
 ```sql
SELECT S.sname 
FROM Student S
WHERE S.age > ALL 
(SELECT S2.age 
FROM Student S2
WHERE S2.gpa = 1.0 )
```

## GROUP BY
```sq
SELECT DISTINCT target-list
FROM relation-list
WHERE condition
GROUP BY grouping-list
HAVING group qualifications
``` 
 - **Target-list**: 
1. attribute lists.
2. terms with aggregate functions.
 - **Grouping-list:** attributes in `target-list` must also be in the `grouping-list`.
 - **Group qualification:** restrict what groups we want. It is optional. It can depend on the `grouping list` or the `aggregate functions`.\
&nbsp;
 - **Query 13**: for each grade, find the number of database students receiving that grade.
```sql
SELECT E.grade, COUNT(E.sid)
FROM Enroll E
WHERE E.cid = 501 
GROUP BY E.grade 
```
 - **Query 14**: for each grade higher than 'F', find the number of database students receiving that grade in database.
```sql
SELECT E.grade, COUNT(E.sid)
FROM Enroll E
WHERE E.cid = 501
GROUP BY E.grade
HAVING E.grade < 'F'
```
 