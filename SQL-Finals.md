# SQL Finals
## 2015
### Relational Schema
![enter image description here](https://lh3.googleusercontent.com/W9dkqsaj22DsuahJYbA8QtvtAMVSMvZPwMQVQq76xFVFEN5VEqsaLfekjksNQm3ohVBoRPC4-IW2)
### Tables
```sql
CREATE TABLE Company(
name VARCHAR(50),
specialization VARCHAR(MAX),

CONSTRAINT Company_primary_key1
PRIMARY KEY(name)
);

CREATE TABLE Department(
deptName VARCHAR(100),
location VARCHAR(MAX),
company VARCHAR(50),
budget REAL,

CONSTRAINT Department_primary_key
PRIMARY KEY(deptName),

CONSTRAINT Department_foreign_key1
FOREIGN KEY(company) REFERENCES Company ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE Employee(
empId INT IDENTITY,
name VARCHAR(50),
assigneddepartment VARCHAR(100),
manager INT,
gender BIT,
baselocation VARCHAR(MAX),
salary REAL,

CONSTRAINT Employee_primary_key
PRIMARY KEY(empId),

CONSTRAINT Employee_foreign_key1
FOREIGN KEY(assigneddepartment) REFERENCES Department,

CONSTRAINT Employee_foreign_key2
FOREIGN KEY(manager) REFERENCES Employee
);

CREATE TABLE Project(
projectname VARCHAR(50),
company VARCHAR(50),
baselocation VARCHAR(MAX),

CONSTRAINT Project_primary_key
PRIMARY KEY(projectname),

CONSTRAINT Project_foreign_key1
FOREIGN KEY(company) REFERENCES Company ON DELETE SET NULL ON UPDATE CASCADE
);

CREATE TABLE WorksIn(
employee INT,
project VARCHAR(50),
location VARCHAR(MAX),
percentage INT,

CONSTRAINT WorksIn_primary_key
PRIMARY KEY(employee, project),

CONSTRAINT WorksIn_foreign_key1
FOREIGN KEY(employee) REFERENCES Employee ON DELETE CASCADE ON UPDATE CASCADE,

CONSTRAINT WorksIn_foreign_key2
FOREIGN KEY(project) REFERENCES Project ON DELETE CASCADE ON UPDATE CASCADE
);
```
### Exercise 5
- **(a)** Find the number of employees in the companies specialized in `Computer Science`. Return the `name` of the company and the `number` of its employees.
```sql
SELECT C.name, COUNT(*)
FROM Company C
	INNER JOIN Department D
	ON D.company = C.name
	INNER JOIN Employee E
	ON D.deptName = E.assigneddepartment
WHERE C.specialization = 'Computer Science'
GROUP BY C.name;
```
- **(b)** Get the `names` of departments located in `Toronoto` with a budget `less than` the `sum of the salaries` of its employees.
```sql
SELECT D.deptName
FROM Department D
WHERE D.location = 'Toronto' AND D.budget <
(
SELECT SUM(E.salary)
FROM Employee E
	INNER JOIN Department D1
	ON E.assigneddepartment = D1.deptName
WHERE D1.deptName = D.deptName;
);
```
- **(c)** Get the `names` of employees who `have worked/are working` in `all the projects` of `his/her company`.
```sql
SELECT DISTINCT E1.name
FROM Employee E1
	INNER JOIN Department D
	ON E1.assigneddepartment = D.deptName
	INNER JOIN WorksIn WI1
	ON WI1.employee = E1.empId
WHERE NOT EXISTS(
SELECT P1.projectname
FROM Project P1
WHERE P1.company = D.company
EXCEPT
SELECT P2.projectname
FROM Project P2
	INNER JOIN WorksIn WI
	ON  WI.project = P2.projectname
WHERE WI.employee = E1.empId	
);	
```
## 2011
### Relational Schema
![enter image description here](https://lh3.googleusercontent.com/GGjgmJDSObMPkZW9PxoHjUys2mWpWEu8taGKNMHyeKqaUN8UGV589RjjPLnS5meBrbCC0fl1Xs8v)

### Exercise 3
 - **(a)** All the data of the `female` `students` who have never borrowed a book.
 ```sql
SELECT P.*
FROM Person P
	LEFT OUTER JOIN Borrower B
	ON P.MAT = B.MAT
WHERE P.SEX = 'Female' AND B.MAT IS NULL;	
```
- **(b)** The full name of the students being co-author of at least one book.
```sql
SELECT (P.FNAME = ' ' + P.MINIT + ' ' + P.LNAME) AS "FULL NAME"
FROM Person P
	INNER JOIN Author A
	ON P.IDP = A.IDP
WHERE P.MAT IS NOT NULL AND EXISTS (
SELECT *
FROM Author A1
WHERE A1.ISBN = A.ISBN AND A1.IDP <> A.IDP
);	
```
- **(c)** The `name` and `ISBN` of the books for which `at least 2 copies` are `available for rent`.
```sql
SELECT B.Title, B.ISBN
FROM Book B
WHERE 2 <= ((
SELECT COUNT(*)
FROM Copy C
WHERE C.ISBN = B.ISBN)
EXCEPT
(
SELECT COUNT(*)
FROM Copy C1
	INNER JOIN Borrower Bo
	ON C1.IDC = Bo.IDC
WHERE C1.ISBN = B.ISBN AND Bo.returned = FALSE;
)
);
```
- **(d)** The full name of authors having their full name longer than 15 characters and having a surname that includes the string `'ov'`.
```sql
SELECT (P.FNAME + ' ' + P.MINIT + ' ' + P.LNAME) AS "FULL NAME"
FROM Person P
	INNER JOIN Author A 
	ON P.IDP = A.IDP
WHERE P.LNAME LIKE '%ov%' AND (LENGTH(P.FNAME) + LENGTH(P.MINIT) + LENGTH(P.LNAME)) > 15;	
```
## 2012
### Relational Schema
![enter image description here](https://lh3.googleusercontent.com/uKuobTnWq-7zs2FdDbBtbMVkvhfP7Sfc5Pa1C0Rz67o2AvLZi_PCW9Zsyvwh44mH2ejoxmYIureV)
### Tables
```sql
CREATE TABLE Animals(
ID INT IDENTITY,
Name VARCHAR(50),
PrevOwner VARCHAR(50),
DateAdmitted DATE,
Type VARCHAR(50),

CONSTRAINT Animals_primary_key
PRIMARY KEY(ID),
);

CREATE TABLE Adopter(
SIN INT IDENTITY,
Name VARCHAR(50),
Address VARCHAR(100),
OtherAnimals INT,

CONSTRAINT Adopter_primary_key
PRIMARY KEY(SIN)
);
CREATE TABLE Adoption(
AnimalID INT,
SIN INT,
AdoptDate DATE,
chipNO INT,

CONSTRAINT Adoption_primary_key
PRIMARY KEY(AnimalID, SIN),

CONSTRAINT Adoption_foreign_key1
FOREIGN KEY(AnimalID) REFERENCES Animals ON DELETE CASCADE ON UPDATE CASCADE,

CONSTRAINT Adoption_foreign_key2
FOREIGN KEY(SIN) REFERENCES Adopter ON DELETE CASCADE ON UPDATE CASCADE
);
```
### Exercise 3
 - **(1)** Retrieve the `total number` of `dogs` that were bought to the `Humane Society` on `18 April 2000`.
```sql
SELECT COUNT(*)
FROM Animals An
WHERE An.Type = 'Dog' AND An.DateAdmitted = '2000/4/18';
```
 - **(2)** List the name of the adopter who has adopted every type of animal.
 ```sql
SELECT Adpter.Name AS "Name of Adopter of all Types"
FROM Adopter Adpter
WHERE NOT EXISTS (
SELECT DISTINCT An.Type
FROM Animals An
EXCEPT
SELECT DISTINCT An1.Type
FROM Animals An1
	INNER JOIN Adoption Adptn1
	ON Adptn1.AnimalID = An1.ID
WHERE Adptn1.SIN = Adpter.SIN;	
```
- **(3)** List the types of animals who have not had any adoptions.
```sql
SELECT DISTINCT An.Type
FROM Animals An
	LEFT OUTER JOIN Adoption Adptn
	ON An.ID = Adptn.AnimalID
WHERE Adptn.AnimalID IS NULL;
```
- **(4)** For each adopter who has made at least two adoptions, list their names and addresses.

```sql
SELECT Adpter.Name, Adpter.Address
FROM Adopter Adpter
WHERE 2 <=
(
SELECT COUNT(*)
FROM Adoption Adptn
	INNER JOIN Adopter Adpter1
	ON Adptn.SIN = Adpter1.SIN
WHERE Adpter.SIN = Adpter1.SIN;	
);
```
## 2007
### Relational Schema
![enter image description here](https://lh3.googleusercontent.com/VePlUb1ezoQDQp1qMTOEDqqMP4vLYhONS2RLL2e5UZJsh39VrQEdawqLcnjPsnZIvea59GomvVsx)
### Tables
```sql
CREATE TABLE Instructor(
inst_name VARCHAR(50),
street VARCHAR(100),
city VARCHAR(100),
center_name VARCHAR(100),
salary DECIMAL(20,4),

CONSTRAINT Instructor_primary_key
PRIMARY KEY(inst_name),

CONSTRAINT Instructor_foreign_key1
FOREIGN KEY(center_name) REFERENCES Center ON DELETE SET NULL ON UPDATE CASCADE
);

CREATE TABLE Center(
center_name VARCHAR(100),
city VARCHAR(100),

CONSTRAINT Center_primary_key
PRIMARY KEY(center_name)
);

CREATE TABLE Supervises(
inst_name VARCHAR(50),
supervisor_name VARCHAR(50),

CONSTRAINT Supervises_primary_key
PRIMARY KEY(inst_name, supervisor_name),

CONSTRAINT Supervises_foreign_key1
FOREIGN KEY(inst_name) REFERENCES Instructor ON DELETE CASCADE ON UPDATE CASCADE,

CONSTRAINT Supervises_foreign_key2
FOREIGN KEY(supervisor_name) REFERENCES Instructor
);
```
### Exercise 5
- **(a)** Find all instructors in the database who `earn more` than `every` instructor at the center called `Shape It`.
```sql
SELECT Inst.*
FROM Instructor Inst
WHERE Inst.salary > ALL (
SELECT Inst1.salary
FROM Instructor Inst1
	INNER JOIN CENTER C
	ON C.center_name = Inst1.center_name
WHERE C.center_name = 'Shape It'
);
```
- **(b)** Find the center that has the `most instructors`. The `name` of the center as well as the `number of instructors` should be part of the output.

```sql
SELECT Inst.center_name, COUNT(*)
FROM Instructor Inst
GROUP BY Inst.center_name
HAVING COUNT(*) = 
(
SELECT MAX(InstCount.maxCount) FROM
(
SELECT COUNT(*) AS maxCount
FROM Instructor Inst2
GROUP BY Inst2.center_name
) AS InstCount
);
```
- **(c)** List the name of instructor who supervises the most instructors.
```sql
SELECT S.supervisor_name AS "Most Supervising Instructors"
FROM Supervises S
GROUP BY S.supervisor_name
HAVING COUNT(*) =
(
SELECT MAX(InstCount.maxCount) FROM
(
SELECT COUNT(*) AS maxCount
FROM Supervises S1
GROUP BY S1.supervisor_name
) AS InstCount
);
```
 - **(d)** For each center give the `total number` of `instructors` working in that center and the `total of their salaries`.
```sql
SELECT Inst.center_name, COUNT(*), SUM(Inst.salary)
FROM Instructor Inst
GROUP BY Inst.center_name;
```
- **(e)** List the centers in which no instructor is supervised by another instructor.

```sql
SELECT C.*
FROM Center C
WHERE NOT EXISTS (
SELECT *
FROM Supervises S
	INNER JOIN Instructor Inst
	ON S.inst_name = Inst.inst_name
WHERE Inst.center_name = C.center_name
);
```
- **(f)** Delete all tuples in the Instructor relation for all instructors working at `Shape it` center.
```sql
DELETE FROM Instructor
WHERE center_name = 'Shape It';
```

## 2008
### Relational Schema
![enter image description here](https://lh3.googleusercontent.com/8E67aPNq2H-0FFSgBzcHRfKohUJy_pf8zqDLYvT-bimkB4Cy-dOY9r6gSgHcxtClOGOovXV6P8bu)
### Tables
```sql
CREATE TABLE Library(
id INT IDENTITY, 
name VARCHAR(100),
location VARCHAR(MAX),

CONSTRAINT Library_primary_key
PRIMARY KEY(id)
);

CREATE TABLE Author(
id INT IDENTITY,
full_name VARCHAR(MAX),

CONSTRAINT Author_primary_key
PRIMARY KEY(id)
);

CREATE TABLE Material(
id INT IDENTITY,
name VARCHAR(100),
type_id INT,
library_id INT,

CONSTRAINT Material_primary_key
PRIMARY KEY(id),

CONSTRAINT Material_foriegn_key1
FOREIGN KEY(type_id) REFERENCES MaterialType ON DELETE SET NULL ON UPDATE CASCADE,

CONSTRAINT Material_foreign_key2
FOREIGN KEY(library_id) REFERENCES Library ON DELETE CASCADE ON UPDATE CASCADE,
);

CREATE TABLE MaterialType(
id INT IDENTITY,
name VARCHAR(100),

CONSTRAINT MaterialType_primary_key
PRIMARY KEY(id),
);

CREATE TABLE AuthorMaterial(
material_id INT,
author_id INT,

CONSTRAINT AuthorMaterial_primary_key
PRIMARY KEY(material_id, author_id),

CONSTRAINT AuthorMaterial_foreign_key1
FOREIGN KEY(material_id) REFERENCES Material ON DELETE CASCADE ON UPDATE CASCADE,

CONSTRAINT AuthorMaterial_foreign_key2
FOREIGN KEY(author_id) REFERENCES Author ON DELETE CASCADE ON UPDATE CASCADE
);
CREATE TABLE Borrower(
id INT IDENTITY, 
first_name VARCHAR(50) NOT NULL,
last_name VARCHAR(50) NOT NULL,
date_of_birth DATETIME,
age AS YEAR(CURRENT_TIMESTAMP) - YEAR(date_of_birth),
app_no VARCHAR(30),

CONSTRAINT Borrower_unique1
UNIQUE(app_no),

CONSTRAINT Borrower_primary_key
PRIMARY KEY(id)
);

CREATE TABLE BorrowedMaterial(
borrower_id INT,
material_id INT,
borrowing_date DATE,

CONSTRAINT BorrowedMaterial_primary_key
PRIMARY KEY(borrower_id, material_id, borrowing_date),

CONSTRAINT BorrowedMaterial_foreign_key1
FOREIGN KEY(borrower_id) REFERENCES Borrower ON DELETE CASCADE ON UPDATE CASCADE,

CONSTRAINT BorrowedMaterial_foreign_key2
FOREIGN KEY(material_id) REFERENCES Material ON DELETE CASCADE ON UPDATE CASCADE
);
```
- **Note:** Instead of `YEAR(CURRENT_TIMESTAMP) - YEAR(date_of_birth)`, you can use `DATEDIFF(YEAR, date_of_birth, getdate())`.

### Exercise 2
- **(c)(1)** A stored procedure that is called "getMaterialByApp_no" that is given as an input the app_no and its result should be a single occurrence of each material borrowed by this borrower together with its type name.
```sql
CREATE PROC getMaterialByApp_no

@Application_Number VARCHAR(30)

AS
BEGIN


SELECT DISTINCT M.name, MT.name
FROM BorrowedMaterial BM
	INNER JOIN Material M
	ON BM.material_id = M.id
	INNER JOIN MaterialType MT
	ON M.type_id = MT.id
	INNER JOIN Borrower B
	ON B.id = BM.borrower_id
WHERE B.app_no = @Application_Number


END
GO
```

 - **(c)(2)** A stored procedure that is called "getAverageBorrowRate" that is given as an input the material_id, start_date and end_date and should return as an output a single value that is the average number of borrows for this material between the start and end date only.
 ```sql
CREATE PROC getAverageBorrowRate

@Material_ID INT,
@Start_Date DATETIME,
@End_Date DATETIME,
@Average REAL OUTPUT

AS 
BEGIN


SELECT COUNT(*) AS "TOTAL"
INTO TEMP
FROM BorrowedMaterial BM
WHERE BM.borrowing_date BETWEEN @Start_Date AND @End_Date
	   AND BM.material_id = @Material_ID
GROUP BY BM.borrower_id, BM.material_id;

SELECT @Average = AVG(T.TOTAL)
				      FROM TEMP T;


END
GO
```
- **(d)(1)** Find all the authors who published a material with type "Novel". In addition the material's name should start with "Love" and ends with "war".
```sql
SELECT A.*
FROM AuthorMaterial AM
	INNER JOIN Material M
	ON M.id = AM.material_id
	INNER JOIN Author A
	ON AM.author_id = A.id
	INNER JOIN MaterialType MAT
	ON MAT.id = M.type_id
WHERE MAT.name = 'Novel' AND M.name LIKE 'Love%war';
```
- **(d)(2)** Find the names of all the materials that don't have a known author.
```sql
SELECT M.*
FROM Material M
WHERE M.id NOT IN (
SELECT DISTINCT AM.material_id
FROM AuthorMaterial AM
);
```
- **(d)(3)**  Display the IDs and the names of the borrowers who borrowed materials after the first of
January 2009 (I.e.‘1/1/2009’) with more than 5 days. You should also display the names and
the IDs of the materials borrowed by the selected borrower along with number of days passed
from the borrowing date till the first of Jan 2009. (I.e. the number of days passed is equal to
the difference between borrowing date and the first of January 2009).

```sql
SELECT B.id, B.first_name, B.last_name, M.id, M.name, DATEDIFF(YEAR, '2009/1/1', BM.borrowing_date) AS "Number of Days"
FROM BorrowedMaterial BM
	INNER JOIN Borrower B
	ON B.id = BM.borrower_id
	INNER JOIN Material M
	ON M.ID = BM.material_id
WHERE DATEDIFF(YEAR, '2009/1/1', BM.borrowing_date) > 5;
```
 - **(d)(4)** Find the names and IDs of the libraries that hold at least half of the number of all materials with type "Novel".
```sql
SELECT L.id, L.name
FROM Library L
	INNER JOIN Material M
	ON M.library_id = L.id
	INNER JOIN MaterialType MT
	ON MT.id = M.type_id
WHERE MT.name = 'Novel'
GROUP BY L.id, L.name
HAVING COUNT(*) >=
(
SELECT COUNT(*)
FROM Material M1
	INNER JOIN MaterialType MT1
	ON M1.type_id = MT1.id
WHERE MT1.name = 'Novel'
)/2;
```
- **(d)(5)** Find the name of the borrowers who borrowed at least two different material types.
```sql
SELECT (B.first_name + ' ' + B.last_name) AS "Name"
FROM Borrower B
	INNER JOIN BorrowedMaterial BM
	ON B.id = BM.borrower_id
	INNER JOIN Material M
	ON M.id = BM.material_id
	INNER JOIN MaterialType MT
	ON M.type_id = MT.id
GROUP BY B.id, B.first_name, B.last_name
HAVING COUNT(DISTINCT(MT.id)) >=2;
```
- **(e)(1)** For every material type, it shows the material id, material name, material type name and number of borrows of that particular material. It only shows materials who have the lowest number of borrows within their material type:
```sql
SELECT M1.name, M1.id, MT1.name, COUNT(*) AS "NumberOfBorrows"
FROM Material M1, BorrowerMaterial BM1, MaterialType MT1
WHERE BM1.material_id = M1.id AND MT1.id = M1.type_id
GROUP BY M1.name, M1.id, MT1.name
HAVING COUNT(*)  = 
(
SELECT MIN(T.MC)
FROM 
(
SELECT COUNT(*) AS MC, M2.id
FROM BorrowedMaterial BM2, Material M2
WHERE BM2.material_id = M2.id AND M2.type_id = MT1.id
GROUP BY M2.id
) AS T
);
```
- **(e)(2)** Display all the "Novel" books borrowed by people who have borrowed "The Green Mile" before. However, the material "The Green Mile" itself will be discarded.
```sql
SELECT M1.name
FROM Material M1, BorrowedMaterial BM1, MaterialType MT1
WHERE M1.type_id = MT1.id AND M1.name <> 'The Green Mile'
	  AND MT1.name = 'Novel' AND M1.id = BM1.material_id
	  AND BM1.borrower_id IN
	  (
	  SELECT BM2.borrower_id
	  FROM Material M2, BorrowedMaterial BM2
	  WHERE M2.id = BM2.material_id AND M2.name = 'The Green Mile');
```
## 2006
### Relational Schema
![enter image description here](https://lh3.googleusercontent.com/cZAB-Wn-Cv4IrDgFW4zXYSzzaQ6YiOqjfU02NNefF87NddmT3uahsLb3tLAI4lFFefyzjAfHbHqi)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/gNU4OM55udPjycda5VWNfJjdzCbLRm0TqXPZIkRkTs_MOPoP6JfbgamQjfAuRx8r9kbYFC5lalWX)
### Tables
```sql
-- Exercise 3
CREATE TABLE Supplement(
Name VARCHAR(50),
Supplier VARCHAR(MAX),

CONSTRAINT Supplement_primary_key
PRIMARY KEY(Name)
);

CREATE TABLE Substance(
Substance VARCHAR(100),
Daily_Value BIGINT,
Unit VARCHAR(20),

CONSTRAINT Substance_primary_key
PRIMARY KEY(Substance)
);

CREATE TABLE Content(
Name VARCHAR(50),
Substance VARCHAR(100),
Quantity BIGINT,

CONSTRAINT Content_primary_key
PRIMARY KEY(Name, Substance),

CONSTRAINT Content_foreign_key1
FOREIGN KEY(Name) REFERENCES Supplement ON DELETE CASCADE ON UPDATE CASCADE,

CONSTRAINT Content_foreign_key2
FOREIGN KEY(Substance) REFERENCES Substance ON DELETE CASCADE ON UPDATE CASCADE
);

INSERT INTO Supplement
VALUES('Centrum','Lederle'), 
	  ('Aspirin','Bayer');

INSERT INTO Substance
VALUES('Vitamin A', 5000, 'IU'),
	  ('Vitamin C',60,'mg'),
	  ('Biotin',300,'mcg'),
	  ('Iron',18,'mg');

INSERT INTO Content
VALUES('Centrum','Vitamin A',5000),
	  ('Aspirin','Vitamin A',5000),
	  ('Centrum','Vitamin C',60),
	  ('Aspirin','Vitamin C',60),
	  ('Centrum','Biotin',30),
	  ('Centrum','Iron',18),
	  ('Aspirin','Iron',27);
-- Exercise 8
CREATE TABLE Building(
BNo INT IDENTITY,
Area VARCHAR(MAX),
ZIP VARCHAR(4),
Built VARCHAR(4),

CONSTRAINT Building_primary_key
PRIMARY KEY(BNo)
);

CREATE TABLE Apartment(
BNo INT,
ANo INT,
Bedrooms INT,
Baths INT,

CONSTRAINT Apartment_primary_key
PRIMARY KEY(BNo, ANo),

CONSTRAINT Apartment_foreign_key1
FOREIGN KEY(BNo) REFERENCES Building ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE Contract(
CNo INT IDENTITY,
BNo INT,
ANo INT,
Start DATETIME,
Tenant VARCHAR(100),
RENT BIGINT,
BALANCE BIGINT,

CONSTRAINT Contract_primary_key
PRIMARY KEY(CNo),

CONSTRAINT Contract_foreign_key1
FOREIGN KEY(BNo, ANo) REFERENCES Apartment ON DELETE CASCADE ON UPDATE CASCADE
);
DROP TABLE Contract;
INSERT INTO Building
VALUES('Katameyya','1211','2000'),
	  ('Zamalek', '1322','1965');

INSERT INTO Apartment
VALUES(1,305,2,2),
	  (2,722,1,1),
	  (2,726,1,1);

INSERT INTO Contract
VALUES(1,305,'2015/12/01','Maria Springer',1000,0),
	  (2,726,'2005/06/01','Nagui Salem',2500,100),
	  (2,722,'2000/01/01','Sara Mina',2500,-70);
```
### Exercise 3
- **(a)** Find all nutrition supplements containing `Iron`. Display the `name of the supplement` and the `quantity of iron`.
```sql
SELECT C.Name, C.Quantity
FROM Content C
WHERE C.Substance = 'Iron';
```
- **(b)** List all substances which are in `Centrum`, displaying the `name`, `quantity` and `unit`. 
```sql
SELECT S.Substance, C.Quantity, S.Unit
FROM Content C
	INNER JOIN Substance S
	ON S.Substance = C.Substance
WHERE C.Name = 'Centrum';
```
- **(c)** List all the nutrition supplements that contain more than the recommended daily value of any substance, displaying the `name`, `supplier` and `substance`.
```sql
SELECT C.Name, C.Substance, Supp.Supplier
FROM Content C
	INNER JOIN Substance S
	ON C.Substance = S.Substance
	INNER JOIN Supplement Supp
	ON Supp.Name = C.Name
WHERE C.Quantity > S.Daily_Value;
```
- **(d)** List the nutrition supplements that do not contain Biotin.
```sql
SELECT DISTINCT Supp.*
FROM Content C
	INNER JOIN Supplement Supp
	ON C.Name = Supp.Name
WHERE C.NAME IN (
SELECT DISTINCT C1.Name
FROM Content C1
EXCEPT
SELECT C2.Name
FROM Content C2
WHERE C2.Substance = 'Biotin');

-- Alternative Solution
SELECT DISTINCT Supp.*
FROM Content C
	INNER JOIN Supplement Supp
	ON C.Name = Supp.Name
WHERE NOT EXISTS (
SELECT C1.*
FROM Content C1
WHERE C1.Name = C.Name AND C1.Substance = 'Biotin'
);
```
- **(e)** Display the `name` and `supplier` of these nutrition supplements that contain `Vitamin C` but `no other substance`.
```sql
SELECT Supp.*
FROM Content C
	INNER JOIN Supplement Supp
	ON C.Name = Supp.Name
WHERE NOT EXISTS (
SELECT C1.*
FROM Content C1
WHERE C1.Name = C.Name AND C1.Substance <> 'Vitamin C'
);
```
### Exercise 8
- **(b)(1)** List all the information about contracts where the tenant name ends with Sameh (eg. Ahmed Sameh, but not Sameh Nagui).
```sql
SELECT C.*
FROM Contract C
WHERE C.Tenant LIKE '%Sameh';
```
- **(b)(2)** List the name and balances of all tenants who owe the company at least double their monthly rent.
```sql
SELECT C.Tenant, C.Balance
FROM Contract C
WHERE C.Balance >= (C.Rent*2);

```
- **(b)(3)** List the `building number` and `apartment number` of all apartments with 2 or 3 bedrooms and exactly 2 bathrooms i.e. either having 2 bedrooms and 2 bathrooms or 3 bedrooms and 2 bathrooms.
```sql
SELECT A.BNo, A.ANo
FROM Apartment A
WHERE A.Bedrooms IN (2,3) AND A.Baths = 2;
```
- **(b)(4)** For each area, display the building number renting the lowest-rent 1-bedroom-AND-1 bathroom apartment.
```sql
SELECT B1.Area, B1.BNo, C1.Rent
FROM Building B1
	INNER JOIN Apartment A1
	ON B1.BNo = A1.BNo
	INNER JOIN Contract C1
	ON C1.ANo = A1.ANo AND C1.BNo = A1.BNo
WHERE A1.Bedrooms = 1 AND A1.Baths = 1
GROUP BY B1.Area, B1.BNo, C1.Rent
HAVING C1.Rent  = 
(
SELECT MIN(C2.Rent)
FROM Building B2
	INNER JOIN Apartment A2 
	ON B2.BNo = A2.BNo
	INNER JOIN Contract C2
	ON C2.BNo = A2.BNo and C2.ANo = A2.ANo
WHERE A2.Bedrooms = 1 AND A2.Baths = 1 AND B2.Area = B1.Area
);
```
- **(b)(5)** List all the apartments rented in Zamalek, ordering them (descendingly) according to their monthly rent. If two apartments have the same rent then they should be further sorted (also descendingly) according to their number of bedrooms.
```sql
SELECT A.*
FROM Apartment A
	INNER JOIN Building B
	ON A.BNo = B.BNo
	INNER JOIN Contract C
	ON C.ANo = A.ANo AND C.BNo = A.BNo
WHERE B.Area = 'Zamalek'
ORDER BY C.Rent DESC, A.Bedrooms DESC;
```
- **(b)(6)** In the Contract table, set the balance to 0 for all the tenants who have a starting date before 1-Jan-1999.
```sql
UPDATE Contract
SET Balance = 0
WHERE Start < '1999/1/1';
```
## Sheet 8
### Exercise 2 - Relational Schema
![enter image description here](https://lh3.googleusercontent.com/hLsVNzBOkMzeezs54if5Sq4db0dqbClhh85kfQ4GV8yb6dxrbxWyBlzNfLyphXLEp1Hq6mgUMEvF)
### Exercise 2 - Tables
```sql
CREATE TABLE Doctors(
doctor_id INT IDENTITY,
doctor_name VARCHAR(50),
specialization VARCHAR(MAX),
salary DECIMAL(20,4),

CONSTRAINT Doctors_primary_key
PRIMARY KEY(doctor_id)
);

CREATE TABLE Patients(
patient_id INT IDENTITY,
patient_full_name VARCHAR(MAX),

CONSTRAINT Patients_primary_key
PRIMARY KEY(patient_id)
);

CREATE TABLE Appointment(
patient_id INT,
doctor_id INT,
date DATETIME,

CONSTRAINT Appointment_primary_key
PRIMARY KEY(patient_id, doctor_id,date),

CONSTRAINT Appointment_foreign_key1
FOREIGN KEY(patient_id) REFERENCES Patients ON DELETE CASCADE ON UPDATE CASCADE,

CONSTRAINT Apppointment_foriegn_key2
FOREIGN KEY(doctor_id) REFERENCES Doctors ON DELETE CASCADE ON UPDATE CASCADE
);
```
### Exercise 2 - Questions
- **(1)** Display a list of pairs including the full name of all patients paired with a doctor’s name whom
the patient has/had an appointment with **(if any)**.
```sql
SELECT P.patient_full_name, D.doctor_name
FROM Patients P
	LEFT OUTER JOIN Appointment App
	ON P.patient_id = App.patient_id
	LEFT OUTER JOIN Doctors D
	ON D.doctor_id = App.doctor_id;
```
- **(2)** Find the doctor names who earn more than all those specializing in `"peadiatrics"`.
```sql
SELECT DISTINCT D.doctor_name
FROM Doctors D
WHERE D.salary > ALL (
SELECT D1.salary
FROM Doctors D1
WHERE D1.specialization = 'Peadiatrics'
);
```
- **(3)** Find the doctor names who have had/have appointments with all patients.
```sql
SELECT DISTINCT D.doctor_name
FROM Doctors D
WHERE NOT EXISTS (
SELECT P.patient_id
FROM Patients P
EXCEPT 
SELECT App.patient_id
FROM Appointment App
WHERE App.doctor_id = D.doctor_id
);
```
- **(4)** Find the name of patients who have seen at least two different doctors.
```sql
SELECT DISTINCT P.patient_full_name
FROM Patients P
	INNER JOIN Appointment App
	ON P.patient_id = App.patient_id
GROUP BY P.patient_id, P.patient_full_name
HAVING COUNT(DISTINCT(App.doctor_id)) >=2;
```
- **(5)** For each specialization, give the total number of doctors specializing in it and the total of their salaries. The name of specialty should be part of the output.
```sql
SELECT D.specialization, COUNT(*) AS "Total Number of Doctors" , SUM(D.salary) AS "Sum of Salaries"
FROM Doctors D
GROUP BY D.specialization;
```
- **(6)** Find the id of the patient with the greatest number of appointments.
```sql
SELECT App.patient_id
FROM Appointment App
GROUP BY App.patient_id 
HAVING COUNT(*) = 
(
SELECT MAX(T.maximum) FROM
(
SELECT COUNT(*) AS "maximum"
FROM Appointment App1
GROUP BY App1.patient_id
) AS T
);
```
- **(7)** For each specialization, display the doctor name with the biggest number of appointments.
```sql
SELECT D.specialization, D.doctor_name
FROM Doctors D
WHERE D.doctor_id IN (
SELECT App.doctor_id
FROM Appointment App
GROUP BY App.doctor_id
HAVING COUNT(*) = 
(
SELECT MAX(T.maximum) FROM
(
SELECT COUNT(*) AS "maximum"
FROM Appointment App1
	INNER JOIN Doctors D1
	on D1.doctor_id = App1.doctor_id
WHERE D.specialization = D1.specialization
GROUP BY App1.doctor_id 
) AS T
)
);
```

### Relational Schema - Exercise 4
![enter image description here](https://lh3.googleusercontent.com/06zYYW_7IayjAvX4TdIIbjvAJd8KFhniQKbwyzONkfFHwXETi7zyeZHLoBWWJzqRC7Ysz12aI5YP)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/3rO7DQOoxfBX5czgHv_gPL6IubAZUYpiyXVBPBMyTvyQpO1fi9OBy4QtB7OT51m2pybMo9PAh6N0)
### Tables - Exercise 4
```sql
CREATE TABLE Professors(
PersNr INT IDENTITY, 
Name VARCHAR(50),
Title VARCHAR(50),
Office INT,

CONSTRAINT Professors_primary_key
PRIMARY KEY(PersNr)
);

CREATE TABLE Students(
IDNr BIGINT,
Name VARCHAR(50),
Semester INT,

CONSTRAINT Students_primary_key
PRIMARY KEY(IDNr)
);

CREATE TABLE Lectures(
LecNr BIGINT,
Name VARCHAR(MAX),
Hours INT,
TaughtBy INT,

CONSTRAINT Lectures_primary_key
PRIMARY KEY(LecNr),

CONSTRAINT Lectures_foreign_key1
FOREIGN KEY(TaughtBy) REFERENCES Professors ON DELETE SET NULL ON UPDATE CASCADE
);

CREATE TABLE Prequisites(
Predecessor BIGINT,
Successor BIGINT,

CONSTRAINT Prequisites_primary_key
PRIMARY KEY(Predecessor, Successor),

CONSTRAINT Prequisites_foreign_key1
FOREIGN KEY(Predecessor) REFERENCES Lectures,

CONSTRAINT Prequisites_foreign_key2
FOREIGN KEY(Successor) REFERENCES Lectures
);
CREATE TABLE Attended(
IDNr BIGINT,
LecNr BIGINT,

CONSTRAINT Attended_primary_key
PRIMARY KEY(IDNr, LecNr),

CONSTRAINT Attended_foreign_key1
FOREIGN KEY(IDNr) REFERENCES Students ON DELETE CASCADE ON UPDATE CASCADE,

CONSTRAINT Attended_foreign_key2
FOREIGN KEY(LecNr) REFERENCES Lectures ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE TAs(
PersNr INT IDENTITY,
Name VARCHAR(50), 
Area_of_Expertise VARCHAR(MAX),
Boss INT,

CONSTRAINT TAs_primary_key
PRIMARY KEY(PersNr),

CONSTRAINT TAs_foreign_key1
FOREIGN KEY(Boss) REFERENCES Professors ON DELETE SET NULL ON UPDATE CASCADE
);

CREATE TABLE Examine(
IDNr BIGINT,
LecNr BIGINT,
PersNr INT, 
Grade INT,

CONSTRAINT Examine_primary_key
PRIMARY KEY(IDNr,LecNr,PersNr),

CONSTRAINT Examine_foreign_key1
FOREIGN KEY(IDNr) REFERENCES Students ON DELETE CASCADE ON UPDATE CASCADE,

CONSTRAINT Examine_foreign_key2
FOREIGN KEY(LecNr) REFERENCES Lectures ON DELETE CASCADE ON UPDATE CASCADE,

CONSTRAINT Examine_foreign_key3
FOREIGN KEY(PersNr) REFERENCES Professors
);

SET IDENTITY_INSERT Professors ON;
INSERT INTO Professors(PersNr, Name, Title, Office)
VALUES(2125,'Socrates','Professor',226);
SET IDENTITY_INSERT Professors OFF;
INSERT INTO Professors
VALUES('Russel','Professor',232),
	  ('Kopernikus','Associate Professor',310);
SET IDENTITY_INSERT Professors ON;
INSERT INTO Professors(PersNr, Name, Title, Office)
VALUES(2133,'Popper','Associate Professor',52);
SET IDENTITY_INSERT Professors OFF;
INSERT INTO Professors
VALUES('Augustinus','Associate Professor',309);
SET IDENTITY_INSERT Professors ON;
INSERT INTO Professors(PersNr, Name, Title, Office)
VALUES(2136,'Curie','Professor',36);
SET IDENTITY_INSERT Professors OFF;
INSERT INTO Professors
VALUES('Kant','Professor',7);

INSERT INTO Students
VALUES(24002, 'Xenokrates',18),
	  (25403,'Jonas',12),
	  (26120,'Fichte',10),
	  (26830,'Aristoxenos',8),
	  (27550,'Schopenhaur',6),
	  (28106,'Carnap',3),
	  (29120,'Theophrastos',2),
	  (29555,'Fueurbach',2);

INSERT INTO Lectures
VALUES(5001,'Anthropology',4,2137),
	  (5041,'Ethics',4,2125),
	  (5043,'Cognitive Science',3,2126),
	  (5049,'Maieutics',2,2125),
	  (4052,'Logic',4,2125),
	  (5052,'Philosophy',3,2126),
	  (5216,'Bioethics',2,2126),
	  (5259,'The Vienna Circle',2,2133),
	  (5022,'Faith and Knowledge',2,2134),
	  (4630,'Critique of Judgement',4,2137);

INSERT INTO Prequisites
VALUES(5001,5041),
      (5001,5043),
	  (5001,5049),
	  (5041,5216),
	  (5043,5052),
	  (5041,5052),
	  (5052,5259);

INSERT INTO Attended
VALUES(26120,5001),
	  (27550,5001),
	  (27550,4052),
	  (28106,5041),
	  (28106,5052),
	  (28106,5216),
	  (28106,5259),
	  (29120,5001),
	  (29120,5041),
	  (29120,5049),
	  (29555,5022),
	  (25403,5022),
	  (29555,5001);

SET IDENTITY_INSERT TAs ON;
INSERT INTO TAs(PersNr, Name, Area_of_Expertise, Boss)
VALUES(3002,'Platon','Theory of Ideas',2125);
SET IDENTITY_INSERT TAs OFF;
INSERT INTO TAs
VALUES('Aristotles','Syllogistic',2125),
	  ('Wittgenstein','Theory of Language',2126),
	  ('Rhetikus','Planetry motion',2127),
	  ('Newton','Kepler"s laws',2127),
	  ('Spinoza','God and Nature',2134);

INSERT INTO Examine
VALUES(28106,5001,2126,1),
      (25403,5041,2125,2),
	  (27550,4630,2137,2);

```
### Questions - Exercise 4
- **(a)** Names and ID numbers of students who did not finish their studies on time, i.e, exceeded 10 semesters.
```sql
SELECT S.IDNr, S.Name
FROM Students S
WHERE S.Semester > 10;
```
- **(b)** Names and ID numbers of students who are having more than 12 hours per week.
```sql
SELECT S.IDNr, S.Name
FROM Students S
	INNER JOIN Attended Att
	ON S.IDNr = Att.IDNr
	INNER JOIN Lectures L
	ON L.LecNr  = Att.LecNr
GROUP BY S.IDNr, S.Name
HAVING SUM(L.Hours) > 12;
```
- **(c)** Names and ID numbers of students whose names start with a T.
```sql
SELECT S.IDNr, S.Name
FROM Students S
WHERE S.Name LIKE 'T%';
```
- **(d)** Names and ID numbers of students who are taking the logic course.
```sql
SELECT S.IDNr, S.Name
FROM Students S
	INNER JOIN Attended Att
	ON S.IDNr = Att.IDNr
	INNER JOIN Lectures L
	ON L.LecNr = Att.LecNr
WHERE L.Name = 'Logic';
```
- **(e)** Names and ID numbers of students who are attending more courses than Carnap.
```sql
SELECT S.IDNr, S.Name
FROM Students S
	INNER JOIN Attended Att
	ON S.IDNr = Att.IDNr
GROUP BY S.IDNr, S.Name
HAVING COUNT(Att.LecNr) > (
SELECT COUNT(*)
FROM Students S1
	INNER JOIN Attended Att1
	ON S1.IDNr = Att1.IDNr
WHERE S1.Name = 'Carnap');
```
- **(f)** Which students attended all courses in which they examined?
```sql
SELECT S1.IDNr, S1.Name
FROM Students S1
WHERE NOT EXISTS (
SELECT E.LecNr
FROM Examine E
WHERE E.IDNr = S1.IDNr
EXCEPT
SELECT E1.LecNr
FROM Examine E1
	LEFT OUTER JOIN Attended Att
	ON Att.IDNr = E1.IDNr AND Att.LecNr = E1.LecNr
WHERE E1.IDNr = S1.IDNr AND Att.LecNr IS NOT NULl) AND EXISTS(
SELECT E2.*
FROM Examine E2
WHERE E2.IDNr  = S1.IDNr
);
```