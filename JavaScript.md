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
break, case, catch, default, delete, do ,else, finally, for, function, if,
instanceof, new, return, switch, this, throw, try, typeof, var, void, while, with 
 
#### Reserved Words 
class, const, enum, export, extends, import, super, implements, interface
let, package, private, protected, public, static, yield 

### Functions 
A function is created with an expression that starts with the keyword function. The definition lies between the curly braces, {}. If the function requires parameters these are placed within parentheses, if parameters are not required it is left empty as with other programming languages.  The code snippet below gives multiple examples of how functions may be defined and declared.  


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

#### Async Functions
JavaScript is single threaded, hence promises simplify asynchronous tasks when they are used. However writing promise-based functions is simplified even further when using the 'async' and 'await' keywords. The 'async' keyword indicates that a promise will be returned. 

### Objects  and Classes 
JavaScript also supports object-oriented programming. The language provides us with multiple ways to create an object. An object can be created using any of the following methods:
- using an object literal (to create a single object)
- with the keyword new (to create a single object)
- defining an object constructor which is then used to create objects of the constructed type
- creating an object using Object.create()

Ex1.Using an object literal
```JavaScript
const chip = {brand:"Lays", calories:180};
```
Ex2. Using the keyword new 
```JavaScript
const chip = new Object();
chip.brand = "Lays";
chip.calories = "180";
```

Ex3. Defining an object constructor which is then used to create objects of the constructed type.
```JavaScript
function chip(brand, calories){
  this.brand = brand;
  this.calories = model;
}
```

Ex4. Creating an object using Object.create()
```JavaScript
const chip = Object.create({ brand: "Lays", calories: 180 });
```

Similar to Java,  a class is defined by using the 'class' keyword. The snippet of code below indicates that the declaration of  methods and functions differs. You might have noticed that within the class, methods lack the keyword function. This is a result of function declarations being hoisted versus the class declaration which is not. 

```JavaScript 
public class chip{
  constructor chip(brand, calories){
    this.brand = brand;
    this.calories = calories;
  }

}
```
### Inheritance
Inheritance is also nicely supported. Similar to Java, the keyword 'extends' is used to indicate that a class is inheriting all aspects of the class that is stated after it. 

```JavaScript 
public class potatoChip extends chip{
  constructor chip(brand, calories, type){
    super(brand,calories); 
    this.type = type; 

  }
  getNumOfCals(){
    this.calories;
  }
}
```
The order in which the words 'super' and 'this' appear in the code is crucial. The word 'super' MUST be used before the keyword 'this'. Flipping this will definitely result in an error. 

### Arrays
Arrays can be created using an array literal or the keyword 'new'. 

Ex1.Creating an array using an array literal

```JavaScript 
let arr0 = [1, 2, 3]; 
```

Ex2. Creating an array using the 'new' keyword. 
```JavaScript 
let arr1 = new Array(1,2,3);  
```
### Libraries 
Libraries make our lives as programmers much easier, as they allow us to reuse code that has already been written to solve a problem at hand. Node.js, an interpreter and environment for running JavaScript, contains many built-in useful modules commonly referred to as libraries. The built-in libraries include the assert, buffer, child_process, cluster , crypto and a few more that can be found here,[additional built-in libraries](https://www.w3schools.com/nodejs/ref_modules.asp)

### Working with HTTP Requests
JavaScript allows us to interact with APIs by using XMLHttpRequest, fetch (built-in browser objects), Axios and jQuery(libraries). To use the XMLHttpRequest method one has to first create a XMLHttpRequest object using the 'new' keyword.


### Unit Testing 
JavaScript applications are normally tested using the JEST, a resting framework because of it's simplicity and functionality. Testing is usually done by placing all functions within a module and the actual tests in another. The name of the testing module must include the word 'test' to indicate that it has the testing parameters. Test scripts are ran using the following syntax in the terminal npx jest <nameOfScript>. 

[See references here](https://github.com/CS2613-FA2021/journal-entries-briannaorr1/wiki/JavaScript-References)