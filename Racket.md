### Introduction
Racket came to light in 1995 as the first programming language to support higher-order and safe gradual typing (which made it a great tool for prototyping). As with all programming languages one has to learn the basic syntax to write functional code, hence we will begin our discussion with syntax an semantics. 

### Comments
Comments are generally used for meaningful documentation. A comment can be written using the following, syntax within the code block below. 

```Racket 
; This is a single line comment as it begins with a semicolon
#|This represents a block comment
  as it is enclosed by a number sign and a pipe.
|#

```
### Defining variables and functions
The keyword define is used to bind a name to a value or function definition. This is done as such: 

```Racket
;Defining a variable
(define x 3)

;Defining a function
(define (printMessage) "Have a nice day :)")
(printMessage)
```
The crux of functional programming lies within defining functions and variables, hence the syntax is very important. Parentheses are essential for these definitions as they encompass the definition of the function or variable. So how are these functions called ?To call a function the name of the function is placed within the parentheses and its parameters are passed in one after the other separated by a space. It is  also important to note that functions that return a boolean value are given names which end with a question mark, '?'

Naturally, one may think of arithmetic when thinking of function definitions. Unlike the languages we have previously studied, Racket uses prefix order operation instead of infix (operators are placed between operands)

### Data Structures
Racket has implements the following fundamental data structures: 
- Pairs
- Lists, Association Lists
- Vectors 
- Hash Tables
- Structure 

#### Pairs 
As the name suggests, a pair is a data structure that holds two values which can be accessed by calling the functions car and cdr on the pair. 'car' returns the first value of the pair while 'cdr' returns the last value of the pair. 

```Racket
;Making a pair and returning the 1st element of the pair
(car(cons 3 2))
```

#### Lists
Lists hold a sequence of values, these values can be of any type. 

```Racket
;Making a  list with the keyword list and '
(list 97 88 90)
'(97 88 90)
```
 
