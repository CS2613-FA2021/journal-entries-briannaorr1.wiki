
With Python becoming an increasing popular language, understanding it's functionality and best practices when using it is important. It is a high-level, object-oriented programming language that is widely used in machine learning, cloud computing and big data. The simplicity of the language makes it much easier to learn for new beginners like myself as its syntax is simple and English-like. The sub-sections below dive into what makes Python .... Python.

## Syntax & Semantics 
In learning any new programming language keen attention has to be paid to its syntax and semantics to increase the probability of producing  error-free code. The following sections highlight the required syntax for the characteristics of Python. 

### Functions 
In defining my your own functions, the use of the colon, ':' and indentation becomes apparent. Python uses a colon at the end of a function declaration to indicate that the lines following the colon will run when the function is called.As seen in celToFah function below the lines that define the function are all grouped together forming a block. Indentation is used to group these statements together, helping to denote which lines make up the function definition.

```python
    def celToFah(temp):
    fah = (temp * 9/5) + 32
        return fah
       
```
### Built-in Functions
A range of built in functions are found within the Python Interpreter. The table below includes a few that I have stumbled across. 

|Functions |Definition|
|----------|----------|
|dict()    |Create a new dictionary. |
|input()   |If the prompt argument is present, it is written to standard output without a trailing newline. The function then reads a line from input,|
|          |converts it to a string (stripping a trailing newline), and returns that. When EOF is read, EOFError is raised.                           |
|round()   |Return number rounded to ndigits precision after the decimal point.|
|range()   |returns an an immutable sequence type. |



### Iteration
The first thing that comes to mind when thinking of iteration are loops. The syntax for a while and for loop are shown in the snippets of 
code below.
 
```python
    while n < 5:
         print('Python')
       
```

```python
    for i in range(0,5):
         print('Python')
       
```
When comparing it to other languages the first thing that stands out is the minimal use of brackets. Contrary to other languages, the condition to be checked for the while loop falls between 'while' and ':'. As for the classic for loop, semi-colons are non-existent in this syntax compared to other languages. The keywords 'for', 'in' and the number of iterations that will occur are the fundamental parts of the for loop in Python.

## Supported Paradigms

### Object- Oriented Programming
Python supports all the object-oriented programming concepts. The snippet of code below, shows the basic structure required to create a class. If we were to compare Python with Java, it becomes apparent that the overall structure is the same, i.e. within the class it's constructor and affiliated methods if it has any are defined.
 
```python
    class Berries:
         def__init__(self, name):
           self.name = name
         def getName()
           return self.name
```


This paradigm is also supported by Python and is made clear with the ability to make modules and two special functions map() and filter(), as both of these functions take another function as one of their arguments. The other parameter is an iterable.


### Data Structures and Libraries
Python implements the following data structures:
-Dictionaries
-Tuples
-Lists
-Sets


## Under-the-hood
Contrary to what most people believe Python is actually is both an interpreted and compiled language. It is simply an interpreter with a compiler.

[See references here!]()
[Functional Programming] (https://realpython.com/python-functional-programming/)