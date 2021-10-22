## Introduction

Javascript is a high-level programming language. Javascript runtime environment that allows the javascript to be run on the server-side. Nodejs allows Javascript code to run outside the browser. Nodejs comes with a lot of modules and is mostly used in web development. [1]

References: [JavaScript & Node.js](https://www.geeksforgeeks.org/difference-between-node-js-and-javascript/) [1]

## Syntax and Semantics

Variables [1]
> JavaScript variables can be: `Numbers`, `Strings`, `Objects`, `Arrays`, `Functions`, `Boolean`
> To declare variables, the keywords var, let, and const can be used. var declarations are globally scoped or function scoped while let and const are block-scoped.
>
> JavaScript is a dynamically typed programming language with less rigid syntax around declaring variables. With JavaScript, you don't have to specify what type of data you're saving to a variable. You can also reassign variables to values with different data types. [5]

Functions [2]
> A JavaScript function is a block of code designed to perform a particular task. JavaScript functions are defined with the function keyword. A JavaScript function is executed when "something" invokes it (calls it).

Printing to the console [3]
> We can print to the JavaScript console, by using the `console.log()` method. Using this option is similar to working with a programming language in your computer’s terminal environment.

Equality Comparisons [4]
>>Double equals `==` will perform a type conversion when comparing two things, and will handle NaN, -0, and +0, so NaN != NaN, and -0 == +0
>
>>Triple equals `===` will do the same comparison as double equals, but without type conversion; if the types differ, false is returned.
>
>>`Object.is` does no type conversion and no special handling for NaN, -0, and +0 (giving it the same behaviour as === except on those special numeric values).  

References: [Variables](https://www.w3schools.com/whatis/whatis_js.asp)[1], 
[Functions](https://www.w3schools.com/js/js_function_definition.asp)[2],
[Printing](https://www.digitalocean.com/community/tutorials/how-to-write-your-first-javascript-program)[3],
[Equality Comparisons](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)[4],
[JavaScript](https://www.codecademy.com/resources/blog/java-vs-javascript/)[5]

## Data Structures and Libraries

Data Structures [1]
> Some JavaScript data structures include: `Array`, `Queues`, `Linked List`, `Trees`, `Graphs`, `Hashtable / map`

Libraries [2]
> These various libraries provide pre-written JavaScript code which makes common or complex tasks easy to do. Some benefits of libraries are: `Uniform interface for cross-browser compatible code`, `Higher levels of abstraction`, and `Frameworks`

References: [Data Structures](https://www.educative.io/blog/javascript-data-structures)[1], 
[Libraries](https://webplatform.github.io/docs/concepts/programming/javascript/libraries/)[2]

## Supported Paradigms
Object-Oriented Programming [1]
> JavaScript supports programs written as a collection of classes and objects that can be used for communication. 

Functional Programming [1]
> Functional programming uses reusable and predictable functions, that will always return the same output no matter how many times the function is called, making it less prone to errors.

Event-Driven Programming [1]
> Event-driven programming is a program in which the flow of a program is determined by events - user actions such as mouse clicks and key presses. Users wait for actions/input to continue in the program.

Asynchronous Functions [2]
> An asynchronous function is declared with the async keyword, and the await keyword is permitted within them. The async and await keywords enable asynchronous programming; when you await something that is async, it's not running on the main thread, meaning other things can occur at the same time.

References: [Paradigms](https://ageek.dev/js-paradigms)[1], [Async](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)[2]

## Under the Hood

JavaScript Engines [1]
> The JavaScript engine executes and compiles JavaScript from high-level code to machine-readable code. Every major browser has developed its own JS engine: Google's Chrome uses V8, Safari uses JavaScriptCore, and Firefox uses SpiderMonkey.

Just In Time Compilation [2]
> A common way of compiling the code is by performing ahead-of-time compilation; the code is transformed into machine code before the execution of your program during the compilation stage. This approach is used by many programming languages such as C++ (gcc -c), and Java (javac). To transform the code faster and more effectively for dynamic languages such as JavaScript, a new approach was created called Just-in-Time (JIT) compilation. It combines the best from interpretation and compilation. The program is not compiled all at once, it is compiled as it is executed.

References: [Engines](https://www.freecodecamp.org/news/javascript-under-the-hood-v8/)[1]

## Compare and Contrast
| JavaScript | Java |
| :---: | :---: |
| JavaScript code is run on a browser only | Java creates applications that run in a virtual machine or browser | 
| JavaScript is interpreted directly by a browser in the syntax in which the code has been written | Java code is compiled into bytecode and run on Java Virtual Machine (javac ProgramName.java) |
| JavaScript is a dynamically typed programming language with less rigid syntax around declaring variables. You do not need to specify what type of data you're saving to a variable, variables may also be reassigned to values with different data types | Types must be specified in Java for variables, once you declare a variable as a particular type of data (like a String), it must remain such for its entire lifetime |
