# Regular Expressions (Regex)
 - Type of `regex patterns` is `object`.
 - Used in programming languages to match parts of strings.
 - Between two /--> `/../`
 - `|` or operator can be used to search for multiple different strings BUT no empty spaces in between allowed.

## Flags
 - Matching is case sensitive.
 - The `i` flag placed after the last `/` ignores case differences.
 - The `g` flag placed after the last `/` extracts a pattern more than once/whenever it appears.

## Individual Characters
 - The wild card `.` can match with any character.
 - `Character classes` is an array of characters that should match with a character in that position in the string(Commas are not necessary).
 - Inside a character set, you can define a range of characters to match using a hyphen character: `-`.
 - Negated character sets: set of characters that you do not want to match using a caret character `^`` after the opening bracket and before the characters you do not want to match.\
 &nbsp;
\
"Shorthand character classes" --> 
 - `\w` is a shorthand for alphanumeric characters [A-Za-z0-9].
 - `\W` is the opposite of `\w`.
 - `\d` is a shorthand for digit characters [0-9].
 - `\D` is the opposite of `\d`.
 - `\s` is a shorthand for spaces and some escape sequences [ \r\t\f\n\v].
 - `\S` is the opposite of `\s`.

## Multiple findings of a character
 - Sometimes, you need to match a character (or group of characters) that appears one or more times `in a row`. This means it occurs `at least once`, and `may be repeated`. You can use the `+` character to check if that is the case. 
 - You can use the asterisk `*` to match characters that occur `zero` or `more times` in a `row`.
 - You can specify the possible existence of an element with a question mark, `?`. This checks for `zero` or `one` of the preceding element
 - `Quantity specifiers` --> `{lowerLimit,upperLimit}` --> `{lowerLimit,}`--> `{limit}`--> specifies number of consecutive occurences of a particular character.

## Types of matches 
 - A `greedy match` finds the `longest` possible part of a string that fits the regex pattern and returns it as a match. 
 - A `lazy match`, which finds the `smallest` possible part of the string that satisfies the regex pattern and returns it as a match--> `?` placed after the part that could be excluded.

## Position
 - The carat sign `^` can be used before the regex pattern to ensure that it is matched at the beginning of the string (first character is at the beginning of the string) and it returns true with .test() if it is found at the beginning and false otherwise.
 - The dollar sign `$` can be used after the regex pattern to ensure that it is matched at the end of the string (last character at the end of the string) and it returns true with .test() if is found at the end and false otherwise.

## Lookaheads
- Positive Lookahead --> `(?=...)` --> will look to make sure the element in the search pattern is there, but won't actually match it.
- Negative Lookahead --> `(?!...)` --> will look to make sure the element in the search pattern is not there, but won't actually match it. 

## Capture groups 
 - You can search for `repeat substrings` using capture groups. Parentheses, `()`, are used to find repeat substrings. You put the regex of the pattern that will repeat in between the parentheses.
 - To specify where that repeat string will appear, you use a backslash `\` and then a `number`.
 - .match() returns the match string and the individual capture groups as elements in the array.

## Matching functions
 - syntax for .test(): `myRegex.test(myString)` --> returns `true` or `false`.
 - syntax for .match(): `myString.match(myRegex)` --> extracts the matches and puts them inside an array.
 - syntax for .replace(): `myString.replace(myRegex,newSubString)`.
 - The dollar sign `$` is used to acces indexing of capture groups.\
For example: "Code Camp".replace(/(\w+)\s(\w+)/, '$2 $1');\
// Returns "Camp Code"


## Problems
### Username Conditions: 
1) The only numbers in the username have to be at the end. There can be zero or more of them at the end.\

2) Username letters can be lowercase and uppercase.\

3) Usernames have to be at least two characters long. A two-letter username can only use alphabet letter characters.

### My solution
 - let userCheck = /[a-z]{2}\D*\d*/i; 

### Three numbers separated by two spaces problem solution
 - let reRegex = /^(\d+)(\s)\1\2\1$/; --> ^ at start and $ at end to ensure bigger strings with more than three numbers are not matched.

### Removing whitespace at the beginning and end of a string
 - let hello = "   Hello, World!  ";
 - let wsRegex = /^(\s+)|(\s+)$/g; // Change this line
 - let result = hello.replace(wsRegex,""); // Change this line 