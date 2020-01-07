# Basic Javascript

## Comments:
 - In-line Comments --> `//This is an inline comment`
 - Multi-line Comments --> `/* This is a multi-line`
                            ` comment */`

## Data Types [typeof variableName is used to find type of variable]:
### (Primitive)
 - undefined
 - null
 - boolean
 - string
 - number
 - Symbol --> added in ES6.

 ### (Non-Primitive)
 - object\
 &nbsp;
 - Declaring variables --> var variableName;
 - When variables are first declared, they are given a type of `undefined`.
 - Initializing variables --> var variableName = value;

 ## Escape Sequences:
 |Symbol|Function|
 |:---:|:---:|
|`\'`|  single quote |
|`\"`|  double quote |
|`\\` |  back slash |
|`\n` |  newline |
|`\r` | carriage return  |
| `\t`   | tab  |
| `\b`  |  backspace |
| `\f`  | form feed  |


## Strings and Arrays
- Both have `[] notation` for `indexing`.
- Both have a .length attribute to get number of characters/elements.
- Values at indexes are `immutable` for strings but `mutable` for arrays.
- Arrays are not limited to one single type and elements are put inside two square brackets.
- Arrays have the function `.push(argument)` to push an element at the end of the array.
- Arrays have the function `.pop()` to remove and return the last element of an array.
- Arrays have the function `.shift()` to remove and return the first element of an array.
- Arrays have the function `.unshift(argument)` to push an element at the beginning of the array.
- Arrays have the function `.splice(index,numOfElems)` to `remove` number of `elements specified` starting from the `index` indicated and `returns an array of the removed elements`.
- `splice()` can have more parameters with values that can be pushed in place of the removed elements.
- Arrays have the function `.slice(index1,index2)` which extracts elements starting from index1 and up to but not including index2 and puts them in an array which is then returned.
- Arrays have the function `.indexOf(elem)` which returns `-1` if an elements doesn't exist or returns the index of the specified element.  

## Conditional Operators:
 - `==` --> non-strict operator that tests for equivalence and converts types in what is called `type coercion`.
 - `===` --> strict operator that tests for equivalence and doesn't convert types.
 - `!=` --> non-strict operator that tests for non-equivalence and converts types in what is called `type coercion`.
 - `!==` --> strict operator that tests for equivalence and doesn't convert types.
 - `>` --> non-strict operator that tests if the left-hand element is bigger than the right-hand element and converts types in what is called `type coercion`.
 - `>=` --> non-strict operator that tests if the left-hand element is bigger than or equal the right-hand element and converts types in what is called `type coercion`.
 - `<` --> non-strict operator that tests if the left-hand element is smaller than the right-hand element and converts types in what is called `type coercion`.
 - `<=` --> non-strict operator that tests if the left-hand element is smaller than or equal the right-hand element and converts types in what is called `type coercion`.

## Logical Operators:
- `&&`--> returns true if and only if the operands to the left and right of it are true.
      --> similar to nested if conditions format.
- `||` --> returns true if either of the operands is true.
       --> similar to consecutive if conditions with similar output statements.

## Switch Statements
 - switch(val) {case certainCase: Statement1;Statement2;break}.
 - Javascript using strict equivalence `===` for evaluating the cases.
 - Break statement stops the execution of statements.

## Object variables
- var variableName = {
                       `propertyName1: value,`
                       `propertyName2: value`
                     } 

- Accessing: 
1. One Word String -> `double quotes` or `no double quotes` -> `bracket notation` for double quotes and `dot notation` for no double quotes.
2. Multiple Words String -> `double quotes` only -> `bracket notation` only.
3. Number -> `bracket notation` only
4. variable -> `bracket notation` only.\
&nbsp;
- Properties are `mutable` which means they can be changed using dot or bracket notation.
- Properties can be added.
- Properties can be deleted using `delete` keyword.\
&nbsp;
- Objects have a function called `.hasOwnProperty(string or number or variable)` which checks if it has a certain property.
- `Object.freeze(objectName)` is a function that prevents object properties to be added, altered or deleted. 
- `Object.keys(objectName)` is a function that return an array of strings that contains the property names(the number property names are converted to strings by implicit typecasting).
- `for(var/let/const placeholderPropertName in objectName) {for in body}` allows to iterate over properties in objects.
- Property values that are `constant for all instances of a class` are declared and initialized once and for all.\
Using `className.prototype.propertyName = value;`\
Or they can be grouped together in an object `className.prototype = {propertyName: value};`\
However, setting prototypes object manually removes the constructor property, so you have to plug it in yourself.\
When prototype names are searched using `.hasOwnProperty(propertyName), Javascript returns false`.
- To find whether an object is an instance of a class, there are two ways:\
1. `objectName instanceof className` --> returns true or false.
2. `objectName.constructor === className` --> returns true or false.




## Some Math functions
 - `Math.random()` --> returns a random number between 0(inclusive) and 1(exclusive).
 - Multiplying Math.random() by a number changes the range from (0 to 1) to (0 to that number).
 - `Math.floor()` --> rounds a decimal number down to a whole number.
 - using Math.floor() with Math.random() gives an inclusive range.
 - Alternative solution to get an inclusive range between two specific numbers -->
 `Math.floor(Math.random() * (max-min+1)) + min;`
 - `Math.pow(number,power)` --> return a number raised to that power.

## parseInt

 - Method `parseInt(string)` --> changes a string to a number.
 - If the first character is `not a number` --> it returns `NaN` which is not a number.
 - If other characters except the first one are not numbers, Javascript ignores them.
 - Method `parseInt(string,int)` --> changes a string to a number and the second parameter states the base of the number inside the string so parseInt converts it to a base 10 (decimal).
 - It returns an integer value, thus a floating point number would be rounded down.
 
## Conditional (Ternary) Operator
  - One-Line if-else expression.
  - syntax: `(return) condition ? statements-if-true: statements-if-false;`

# Type coercion explained accoording to https://www.freecodecamp.org/news/js-type-coercion-explained-27ba3d9a2839/ 
&nbsp;
### Explicit Type Coersion (Typecasting):
 - When the intention is explicit.\
**------------------**\
**Primitive Types:**\
**------------------**

|`To string`  | String(value)  |
|:---:|:---:|
| String(123)  |  '123' |
| String(-12.3)   |  '-12.3' |
|  String(null) | 'null'  |
|  String(undefined) |  'undefined' |
| String(true)  | 'true'  |
| String(false)  | 'false'  |
|  String(Symbol('my symbol')) | 'Symbol('my symbol')'  |


|`To boolean`   |  Boolean(value) |
|:---:|:---:|
| Boolean('')  |  false |
|Boolean(0)   | false  |
|Boolean(-0)   |false   |
| Boolean(NaN)  | false  |
|  Boolean(null) | false  |
|Boolean(undefined) | false|

Note: Any value that is not in the list is converted to true, including object, Array, Symbol, function, Date, user-defined type, and so on, including objects and Arrays.\
 &nbsp;\
Boolean({})             // true\
Boolean([])             // true\
Boolean(Symbol())       // true\
Boolean(function() {})  // true\
&nbsp;
- `To number` --> Number(value)\
Number(null)                   // 0\
Number(undefined)              // NaN\
Number(true)                   // 1\
Number(false)                  // 0\
Number(" 12 ")                 // 12\
Number("-12.34")               // -12.34\
Number("\n")                   // 0\
Number(" 12s ")                // NaN\

### Implicit Type Coercion
- When you apply operators to values of different types, like
`1 == null`, `2/’5'`, `null + new Date()`
- Triggered by the surrounding context, like with `if (value) {…}`, where value is coerced to boolean.
------------------\
Primitive Types:\
------------------\
&nbsp;
- `To string` --> binary operator `+` that concatenates two strings
- `To boolean` --> In logical context (if conditions) or triggered by logical operators ( || && !)



