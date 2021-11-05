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
```Racket
;Defining a variable
(define x 3)

;Defining a function
(define (printMessage) "Have a nice day :)")
(printMessage)
```

