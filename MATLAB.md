#### Data Types 
MATLAB is a dynamically typed language, like Python, hence there is no need to declare the data type when declaring variables. The commonly used data types are characters, integers and doubles. 

#### Basis Aritmetic


#### [Functions](https://www.mathworks.com/help/matlab/ref/function.html) 
Many built-in functions are available, such as sqrt(), disp(), sort() and scatter(). However a user can also define their own functions, using the syntax shown in the snippet of code below.In this case the reserved word 'function' is used to indicate the beginning of a function definition while 'end' is used tom define the end of the function definition. The name sum can be used to call the function with the required parameters, 'a' and 'b'. It is best to put these user defined functions at the end of of your script. Placing your defined functions in the script that you would like it to be used in allows you to neglect having to import these functions from another file. If you prefer to have your functions defined in other scripts to implement modules of related functions, be sure to use the statement addpath() and include the name of the folder in which the script is stored within single quotes.Lastly naming  your user defined functions can be problematic if the name is reserved. If you are unsure, MATLAB provides a means of checking for this. Simply type which and the name of your defined function in the command window. If the name is not reserved the message , " [your function] not found' will be displayed. 

``` MATLAB 
function sum = findsTheSum(a, b)
   sum = a + b; 
end
```

## Data Structures 
MATLAB has the following data structures which are commonly referred to as data types in their official documentation. These include: Numeric Types, Character and Strings, Dates and Time, Arrays, Matrices, Tables, Structures and cell arrays. Is important to note that these are all arrays with different functionality. 

#### Tables 
[Tables](https://www.mathworks.com/help/matlab/ref/readtable.html)



[Accessing Data](https://www.mathworks.com/help/matlab/matlab_prog/access-data-in-a-table.html)

