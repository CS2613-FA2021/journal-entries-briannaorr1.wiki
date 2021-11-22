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
Racket's Fundamental Data Structures: 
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
;this constructs a list
(list 97 88 90)

;this is a list as well
'(97 88 90)
```
There is also a special type of list, called an association list where every element is a pair which holds a key and a value.
#### Vectors 
Vectors are deemed as an array of values (as its length is fixed), which are indexed by their location. 

```Racket
;This is a vector
(define vec1(vector "lets" "go" 42))
```

#### Hash Tables
A Hash table maps keys to values, pretty similar to dictionaries in Python. 

#### Structure Types 
User defined data structure with an arbitrary number of fields. Similar to a hash table, a structure allows access to its fields by using the field's name.


#### Mutability of Data Structures 
Pairs, lists and association lists are immutable while hash tables, vectors and the structure type can be made mutable or immutable the choice is yours.  

#### Libraries / Modules 
Racket supports the use of modules and sub-modules. These are typically used using the #lang line followed by the name of the module. The common libraries include : racket/draw, racket/gui, pict and 2htdp/image which are commonly used for dealing with graphics and GUIs. 

#### Working with XML 
The library xml/path provides many useful functionalities for working with XML documents. The following procedures(functions) are very useful for extracting and analyzing data:
- (load-xexpr text): returns an X-expr for the given XML file
- (se-path*/list p xe) : returns all values  specified by the path, p in the X-expression, xe as a list
- (se-path* p xe) : returns the first value of the list that (se-path*/list p xe) returns

