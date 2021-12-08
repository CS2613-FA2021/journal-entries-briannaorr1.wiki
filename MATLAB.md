#### [Arithmetic Operations Summary](https://www.mathworks.com/help/matlab/arithmetic.html) 
| Arithmetic Symbol | Description |
|-------------------|-------------|
| +                 | add numbers or appends strings |
|-                  | subtraction|
|.*                 | multiplies two numbers|
|*                  | performs matrix multiplication|    
|./                 | performs right array division |
|.\               | performs left array division |
|.^                | performs element wise power multiplication|
|.'                | transposes a matrix or vector( rows become columns or vice versa)|
#### [Functions](https://www.mathworks.com/help/matlab/ref/function.html) 
Many built-in functions are available, such as sqrt(), disp(), sort() and scatter(). However a user can also define their own functions, using the syntax shown in the snippet of code below. In this case the reserved word 'function' is used to indicate the beginning of a function definition while 'end' is used tom define the end of the function definition. The name sum can be used to call the function with the required parameters, 'a' and 'b'. It is best to put these user defined functions at the end of of your script. Placing your defined functions in the script that you would like it to be used in allows you to neglect having to import these functions from another file. If you prefer to have your functions defined in other scripts to implement modules of related functions, be sure to use the statement addpath() and include the name of the folder in which the script is stored within single quotes. Lastly naming  your user defined functions can be problematic if the name is reserved. If you are unsure, MATLAB provides a means of checking for this. Simply type which and the name of your defined function in the command window. If the name is not reserved the message , " [your function] not found" will be displayed. 
``` MATLAB 
function sum = findsTheSum(a, b)
   sum = a + b; 
end
```

#### Data Types 
MATLAB is a dynamically typed language, like Python, hence there is no need to declare the data type when declaring variables. The commonly used data types are characters, integers and doubles. 

#### Reading Data In 
External Data is normally needed for analysis.  A few functions commonly used to import data are readmatrix(), readtables() and readcell(). These are used to get the  data into an array or array-like structure for easy access. To index into an array we would use parentheses, stating the index of the data used. In the snippet of code below the first element is being assigned the value 5. 

``` MATLAB 
array = [ 1 2 3 4 5]; 
array(1) = 5;
```

#### Data Structures 
MATLAB has arrays, tables, structures and cell arrays as data structures. It is interesting to note that everything in MATLAB is an array. I find that structures resemble an object as you are able to define fields and assign it a value. Here the structure has an  x-coordinate and y-coordinate.
``` MATLAB 
point =  struct('x-coordinate',12,'y-coordinate',45)
```
Cell arrays are also super beneficial as the allow for the storage of unlike data types. So a string and a  double could be placed within a cell. 

#### Plotting 
MATLAB has many functionalities for getting plotting data which makes it super reliable for data analysis. There are many functions related to visualizing data such as scatter(), title(‘figure title’), xlabel(‘x axis label’), ylabel(‘y axis label’), xticks([1:n]) and axis([xmin xmax ymin ymax]. 


