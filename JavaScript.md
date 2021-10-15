### Introduction
JavaScript is widely used to develop interactive graphical webpages. It was introduced in 1995 as a way to add programs to web pages in the Netscape Navigator browser. Since then, the language has been adopted by graphical web browsers. Throughout this entry we will explore JavaScript's 
syntax, semantics, supported paradigms, data structures, supported libraries and how it carries out the execution of a program. 

The language has the following primitive data types: 
- Numbers
- Boolean
- Strings
- Symbol
- Null 
- Undefined

In addition to this, operators are used. 
|Operators | Type |
|----------|------|
|+  (Addition)|Arithmetic,Binary|
|-  (Subtraction)| Arithmetic, Binary & Unary|
|*  (Multiplication)| Arithmetic, Binary|
|/  (Division)|Arithmetic, Binary|
|typeof|Unary|
|&&  (AND)| Logical, Binary|
|  OR| Logical, Binary|


### Keywords and Reserved Words 
Keywords and reserved words play a crucial role in the development of programs. Below are the few that JavaScript contains. 

#### Keywords
- break
- case 
- catch 
- default
- delete
- do 
- else 
- finally
- for
- function
- if 
- in 
- instanceof 
- new 
- return 
- switch
- this 
- throw
- try 
- typeof
- var
- void 
- while
- with 
 
#### Reserved Words 
- class 
- const 
- enum 
- export 
- extends
- import 
- super 
- implements 
- interface
- let 
- package
- private 
- protected 
- public 
- static 
- yield 

### Functions 
A function is created with an expression that starts with the keyword function. The definition lies between the curly braces, {}. If the function requires parameters these are placed within parentheses , if parameters are not required it is left empty as with other programming languages.  The code snippet below gives multiple examples of how functions may be defined and declared.  


```JavaScript
const sayHello = function(){
 console.log("Hello!"); 
}
```

```JavaScript
//Declaration  Notation
function sayHello(){
 console.log("Hello!"); 
}

```

```JavaScript
//Arrow Notation
const sayHello = () =>{
 console.log("Hello!"); 
}
```
It's important to note that functions within classes are defined without the function key word. 

#### Async Functions
JavaScript is single threaded, hence promises simplify asynchronous tasks when they are used. However writing promise-based functions is simplified even further when using the async and await keywords. The async keyword indicates that a promise will be returned. Within these functions the await keyword can be used.  

### Objects  and Classes 
JavaScript also supports object-oriented programming. The language provides us with multiple ways to create an object. An object can be created using any of the following methods:
- using an object literal (for the creation  of a single object)
- with the keyword new (for the creation  of a single object)
- Defining an object constructor which is then used to create objects of the constructed type
- creating an object using Object.create()

Example of using an object literal
```JavaScript
const chip = {brand:"Lays", calories:180};
```
Example of using the keyword new (for the creation  of a single object)
```JavaScript
const chip = new Object();
chip.brand = "Lays";
chip.calories = "180";
```

Example of defining an object constructor which is then used to create objects of the constructed type.
```JavaScript
function chip(brand, calories){
  this.brand = brand;
  this.calories = model;
}
```

Example of creating an object using Object.create()
```JavaScript
const chip = Object.create({ brand: "Lays", calories: 180 });
```

Similar to Java,  a  class is defined by using the class keyword. The snippet of code below indicates that the declaration of  methods and functions differs. You might have noticed that within the class, methods lack the keyword function. This is a result of function declarations being hoisted versus the class declaration which is not. 

```JavaScript 
public class chip{
  constructor chip(brand, calories){
    this.brand = brand;
    this.calories = calories;
  }

}
```
### Inheritance
Inheritance is also neatly supported. Similar to Java, the keyword 'extends' is used to indicate that a class is inheriting all aspects of the class that is stated after it. 

```JavaScript 
public class potatoChip extends chip{
  constructor chip(brand, calories, type){
    super(brand,calories); 
    this.type = type; 

  }
  
}
```
The key thing to take away from the snippet of code above is the order in which the words 'super' and 'this' are used. The word 'super' MUST be used before the keyword 'this'. Flipping this will definitely result in an error. 

### Arrays
Arrays can be created using an array literal and the keyword 'new'. 

Example of creating an array using an array literal

```JavaScript 
let arr0 = [1, 2, 3]; 
```

Example of creating an array using the 'new' keyword. 
```JavaScript 
let arr1 = new Array(1,2,3);  
```



 
Supports prototypical inheritance

[See references here](https://github.com/CS2613-FA2021/journal-entries-briannaorr1/wiki/JavaScript-References)