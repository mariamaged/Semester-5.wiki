# EcmaScript 6
- `"use strict;"` --> tells Javascript to avoid pitfalls and unsafe coding.
## let
- `var` allows a variable to be declared several times and this causes it to be overwritten.
- `let` lets a variable to be declared only once.
- When you declare a variable with the let keyword inside a block, statement, or expression, its scope is limited to that block, statement, or expression.
- Because they have different scopes, variables can have the same name.

## const 
 - Has all features of let.
 - Read-Only --> once a variable is assigned with const, it cannot be reassigned.
 - A common practice when naming constants is to use all uppercase letters, with words separated by an underscore
 - Arrays can be mutated even though they are declared with const just like how they would with var.

## Anonymous Functions and Parameter/Argument tweeks

 - `Self-executing functions`: the first set of parentheses contain the expressions to be executed, and the second set of parentheses executes those expressions.\
 &nbsp;
 - Functions inside an objects are called `methods`.
 - syntax of `inline functions` : `function() {function body}`
 - We don't need to name these functions because we do not reuse them anywhere else.\
&nbsp;
 - syntax of `arrow functions` : `() => {function body}`
 - When there is `no function body` and only a `return value`, arrow function syntax allows to `omit the keyword return` as well as the `brackets` surrounding the code.\
 &nbsp;
 - 
 
1. `Default parameters` --> kicks in when the argument is not specified (it is undefined).
2. `Rest operator ...arrName`--> stores the comma separated arguments into an array.
3. `Spread operator ...` --> separates an array elements into comma separated arguments to be plugged into a function.

## Deconstructing Assignment

- syntax for objects: `var/let/const {propertyNameWhoseContentToBeCopied:newVariable} = objectVariableName;`\
&nbsp;
\
Note 1: When objects are deconstructed inside a function (inside the body or int he arguments) no need to assign a value of the property to a new variable with a different name because the scopes are different.\
&nbsp;
- syntax for arrays: `var/let/const [newVariable1,newVariable2] = [index0,index1];`
where the value at index0 is assigned to newVariable1 and value at index1 is assigned to newVariable2.\
&nbsp;
\
Note1: commas can be used to reach a specific index.\
Note 2: rest operator can be used to collect a sublist BUT it has to be the last newVariable introduced.


## Strings using Template Literals
- syntax: ``text ${placeholder text} more text``
- The string is multi-line, both in the code and the output. This saves inserting \n within strings.
- When string literals are used inside an array, the output individual strings in the console are in new lines.

## Concise Object Literals
- If propertyName is the same as the value assigned to it then:\
const objectName = (propertyName1,propertyName2) => ({propertyName1,propertyName2});

- If property value is a function then Javascript allows you to remove the function keyword all together and attach the () to the propertyName.


## Classes/ Constructor functions/ creating an instance
 - ES5:\
 syntax of declaring a class: `var/let/const className = function() {constructor function body};`\
 syntax of creating an instance: `var/let/const variableName = new className(arguments);`
 - ES6:\
 syntax of declaring a class: `class className {constructor() {constructor body}}`\
 syntax of creating an instance: `var/let/const variableName = new className(arguments);`\
&nbsp;
 - `Getters and setters:`\
 syntax: get getterName() {return propertyName;}\
 syntax: set setterName(value) {this.propertyName = value;}

## Importing from modules
- syntax for specific imports: `import { functionName or variableName } from "file_path"`
- syntax for importing everything: `import * as objName from "file_path";` //dont forget semicolon
- syntax for importing default export: `import defaultExport from "filepath"`
- The whitespace surrounding the function inside the curly braces is a best practice - it makes it easier to read the import statement.
- In most cases, the file path requires a ./
- `import` is a non-browser feature.

## Exporting to modules
 - syntax for functions: `export {functionName }`
 - syntax for variables: `export var/let/const variableName = value;`
 - syntax for multiple exports: ` export { variableName, functionName }`
 - syntax for fallback value export(no var/let/const)(only one defualt): `export default ..`
 - The whitespace surrounding the function inside the curly braces is a best practice - it makes it easier to read the export statement.
 - `export` is a non-browser feature.