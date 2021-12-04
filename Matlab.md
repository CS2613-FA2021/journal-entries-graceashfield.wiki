## Introduction
The name Matlab stands for MATrix LABoratory. Matlab is a programming platform designed specifically for engineers and scientists to analyze and design systems and products that transform our world. Matlab is used in industry and academia, including deep learning and machine learning, signal processing and communications, image and video processing, control systems, test and measurement, computational finance, and computational biology. [1]

References: [Matlab Mathworks](https://www.mathworks.com/discovery/what-is-matlab.html) [1]

## Syntax and Semantics
> Comments [1]
>> The percent symbol (%) is used for indicating a comment line. Comments can also be written as a block of comments using the block comment operators % { and % }.
>>```matlab
>>x = 9	     % assign the value 9 to x
>>%{ 
>> this is a 
>> block comment 
>>}%
>>```

> Variable Naming [1]
>> Valid variable names start with a letter, followed by letters, digits, or underscores. Matlab is case sensitive, so A and a are not the 
>> same variable
>>```matlab
>>x6
>>lastValue
>>n_factorial
>>```

> Operators [1]
>> Matlab supports commonly used operators and special characters, below are some of the supported.
>> | Operator | Purpose |
>> | :--: | :--:|
>> |+| Plus; addition operator |
>> |-| Minus; subtraction operator |
>> |*| Scalar and matrix multiplication operator |
>> |.*| Array multiplication operator |
>> |^| Scalar and matrix exponentiation operator |
>> |.^| Array exponentiation operator |
>> |( )| Parentheses; encloses function arguments and array indices; overrides precedence |
>> |[ ]|Brackets; enclosures array elements |

> Special Variables & Constants [1]
>> Matlab supports special variables and constants, below are some of the supported.
>> | Name | Meaning |
>> | :--: | :--:|
>> |ans| Most recent answer |
>> |Inf| Infinity |
>> |pi| The number π |

> Functions [2]
>> In Matlab functions are composed of the keyword "function", statements within the function, and then the keyword "end" to end the function.
>> Function declarations are located at the bottom of a script file, or in a separate function file which contains only function definitions. 
>>```matlab
>> function ave = average(x)
>>    ave = sum(x(:))/numel(x); 
>> end
>> z = 1:99;
>> ave = average(z)
>> %ave = 50
>>```

> Loops [3]
>> With loop control statements, you can repeatedly execute a block of code, each loop requires the end keyword. There are two types of loops:
>> * for statements 
>> loop a specific number of times, and keep track of each iteration with an incrementing index variable.
>>```matlab
>> % preallocate a 10-element vector, and calculate five values
>> x = ones(1,10);
>> for n = 2:6
>>     x(n) = 2 * x(n - 1);
>> end
>>```
>>
>> * while statements 
>> loop as long as a condition remains true.
>> ```matlab
>> % find the first integer n for which factorial(n) is a 100-digit number
>> n = 1;
>> nFactorial = 1;
>> while nFactorial < 1e100
>>    n = n + 1;
>>    nFactorial = nFactorial * n;
>> end
>>```

> Plotting [4]
>>  The plot function in Matlab is used to create a graphical representation of some data. It is often very easy to "see" a trend in data when plotted, and very difficult when just looking at the raw numbers.
>> * plot(X,Y) creates a 2-D line plot of the data in Y versus the corresponding values in X.
>> ```matlab
>> x = 0:pi/100:2*pi;
>> y = sin(x);
>> plot(x,y)
>>```
>> <img src="https://user-images.githubusercontent.com/73957809/144478467-e8cd90a5-94e4-4dce-b922-09ecc099a624.png" width="300">

References: [Basic Syntax](https://www.tutorialspoint.com/matlab/matlab_syntax.htm) [1], [Functions](https://www.mathworks.com/help/matlab/ref/function.html) [2], [Loops](https://www.mathworks.com/help/matlab/matlab_prog/loop-control-statements.html) [3], [Plotting](https://www.mathworks.com/help/matlab/ref/plot.html#btzpm1x) [4]

## Data Structures and Libraries
> Data Structures [1]
>> Matlab supports a variety of data structures and types, below are some of the relevant types for this assignment:
>
>> Numeric Types
>
>>> Floating-Point Numbers: represente in either double-precision or single-precision format. The default is double precision.
>>>
>>> Single Precision Math: This example shows how to perform arithmetic and linear algebra with single precision data.
>>>
>>> Integers: Matlab supports 1-, 2-, 4-, and 8-byte storage for integer data. 
>>>
>>> | Creating numeric vairables| |
>>> | :--: | :--: |
>>> | double | Double-precision arrays |
>>> |single | Single-precision arrays |
>>> |int8 | 8-bit signed integer arrays |
>>> |int16 | 16-bit signed integer arrays |
>>> |int32 | 32-bit signed integer arrays |
>>> |int64 | 64-bit signed integer arrays |
>>> |uint8 | 8-bit unsigned integer arrays |
>>> |uint16 | 16-bit unsigned integer arrays |
>>> |uint32 | 32-bit unsigned integer arrays |
>>> |uint64 | 64-bit unsigned integer arrays |
>
>> Characters and Strings
>>> Character arrays and string arrays provide storage for text data in Matlab. A character array is a sequence of characters. A typical use >>> is to store short pieces of text as character vectors, such as c = 'Hello Grace'. A string array is a container for pieces of text. String >>> arrays provide a set of functions for working with text as data. Users can create strings using double quotes, such as str = "Greetings >>> friend". To convert data to string arrays, use the string function.
>>
>> Structures
>>> A structure array is a data type that groups related data using data containers called fields. Each field can contain any type of data. >>> Access data in a structure using dot notation of the form structName.fieldName
>>> ```matlab
>>> % When you have data to put into a new structure, create the structure using dot notation to name its fields one at a time:
>>> s.a = 1;
>>> s.b = {'A','B','C'}
>>> %s = struct with fields:
>>> %   a: 1
>>> %    b: {'A'  'B'  'C'}
>>>```
>>
>> Tables
>>> Arrays in tabular form whose named columns can have different types table is a data type suitable for column-oriented or tabular data that >>> is often stored as columns in a text file or in a spreadsheet. Tables consist of rows and column-oriented variables. Each variable in a 
>>> table can have a different data type and a different size with the one restriction that each variable must have the same number of rows

> Libraries [2]
>> A block library is a collection of blocks that you can use, built-in libraries can be accessed from the Simulink Library Browser. However, these libraries cannot be modified. To enable others to create custom blocks, you can create your own block library and add it to the Library Browser. Creating your own libraries is a useful componentization technique for:
>> * Providing frequently used, and seldom changed, modelling utilities
>> * Reusing components in a model or in multiple models

>> Libraries vs. Toolbox   
>> A toolbox is typically a collection of Matlab functions, and a library a collection of Simulink blocks. Many Matlab toolboxes also offer Simulink libraries as well.

References: [Data-Types](https://www.mathworks.com/help/matlab/data-types.html) [1], [Libraries](https://www.mathworks.com/help/simulink/libraries.html) [2]

## Supported Paradigms
> Matlab is a multi-paradigm programming language. Matlab allows the programmer to use the following major programming paradigms in their 
> codes: [1]
>  
> Functional Programming [2]
>> Matlab supports functional programming, this enables users to work more easily with functions for concise and powerful code.
A few highlights of this way of working:
>>```matlab
>>min_and_max = @(x) [min(x), max(x)];
>>min_and_max([3 4 1 6 2])
>>%ans = 1     6
>>```
>
> Imperative Programming [3]
>> Matlab supports imperative programming, this is a programming paradigm that uses statements that change a program's state.
>>```matlab
>> y = sin(x)
>>```
>
> Procedural Programming [4]
>> Matlab procedural programming allows users to represent data as individual variables or fields of a structure. Users can implement 
>> operations as functions that take the variables as arguments. Programs usually call a sequence of functions, each one of which is passed 
>> data, and then returns modified data. Each function performs an operation or many operations on the data.
>>```matlab
>>function setPrice(obj, newPr)
>> obj.price = newPr;
>> display(obj)
>>end
>>```
>
> Object-Oriented Programming (OOP)
>> Object-oriented programming allows users to group the solver’s configuration parameters (properties) with its functions (methods) into a 
>> single definition, or class. Everything a user will need to properly execute this solver is defined in this class. An object is an 
>> instance of a class. 
>>```matlab
>>classdef BasicClass
>>   properties
>>      Value {mustBeNumeric}
>>   end
>>   methods
>>      function r = roundOff(obj)
>>         r = round([obj.Value],2);
>>      end
>>      function r = multiplyBy(obj,n)
>>         r = [obj.Value] * n;
>>      end
>>   end
>>end
>>```

References: [Intro to Matlab](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html) [1], [Functional](https://www.mathworks.com/matlabcentral/fileexchange/39735-functional-programming-constructs?s_tid=srchtitle) [2], [Imperative](https://ptolemy.berkeley.edu/eecs20/week3/declarative.html) [3], [OO & Procedural](https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html) [4]

## Under the Hood
> Matlab interpreted language
>> A programming-language implementation is a system for executing computer programs. There are two general approaches to programming language >> implementation:
>> * Interpretation: An interpreter takes as input a program in some language, and performs the actions written in that language on some 
>> machine.
>> * Compilation: A compiler takes as input a program in some language, and translates that program into some other language, which may serve >> as input to another interpreter or another compiler.
>
> Matlab development environment
>> Matlab has a downloadable desktop platform that helps users run commands, manage files, and view results. This environment consists of 
>> features such as a command window, file tree, address bar, script editor, and a workspace window. All of these tools together make for a 
>> powerful development environment.

## Grace's Hot Take on Matlab
> Entering my first year of engineering, I made the mistake to declare software right off the bat, so I never had the chance to learn Matlab until now. I am very grateful this course teaches Matlab as I have been putting off another course that requires Matlab knowledge. I found Matlab to be pretty user-friendly and simple for the tasks we were required to do for this assignment, however, I did find it confusing as there are many 'Toolbox' functions that are not known to beginner users such as me. Matlab was very well documented with tons of great examples which are very helpful to beginner users, the only downfall to Matlab is its cost, and I am going to be honest I am not sure why it is so expensive. One more thing I did not like about Matlab is that I kept minimizing the graphing popup and then I thought I broke Matlab because a graph wouldn't pop up when I ran it.
> 
> I do think Matlab would be a great introduction to coding because it's so simple, but it does not provide a great segway into other languages such as Java, this is because its not similar to other languages. 