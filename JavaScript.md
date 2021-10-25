## Introduction

Javascript is a high-level programming language. Javascript runtime environment that allows the javascript to be run on the server-side. Nodejs allows Javascript code to run outside the browser. Nodejs comes with a lot of modules and is mostly used in web development. [1]

References: [JavaScript & Node.js](https://www.geeksforgeeks.org/difference-between-node-js-and-javascript/) [1]

## Syntax and Semantics

Variables [1]
> Some JavaScript variables are: `Numbers`, `Strings`, `Objects`, `Arrays`, `Functions`, `Boolean`
> To declare variables, the keywords var, let, and const can be used. var declarations are globally scoped or function scoped while let and const are block-scoped.
>
> JavaScript is a dynamically typed programming language with less rigid syntax around declaring variables. With JavaScript, you don't have to specify what type of data you're saving to a variable. You can also reassign variables to values with different data types. [5]

Functions [2]
> A JavaScript function is a block of code designed to perform a particular task. JavaScript functions are defined with the function keyword. A JavaScript function is executed when "something" invokes it (calls it). JavaScript functions can be used as values.
>``` js
>function myFunction(p1, p2) {
>  return p1 * p2;   // The function returns the product of p1 and p2
>}
>myFunction(2,3); //returns 6
>let x = myFunction(2,3); // x = function
>```

Printing to the console [3]
> We can print to the JavaScript console, by using the `console.log()` method. Using this option is similar to working with a programming language in your computer’s terminal environment.

Equality Comparisons [4]
>>Double equals `==` will perform a type conversion when comparing two things, and will handle NaN, -0, and +0, so NaN != NaN, and -0 == +0
>
>>Triple equals `===` will do the same comparison as double equals, but without type conversion; if the types differ, false is returned.
>
>>`Object.is` does no type conversion and no special handling for NaN, -0, and +0 (giving it the same behaviour as === except on those special numeric values).  

Classes [6]
> Classes are "special functions", and just as you can define function expressions and function declarations, the class syntax has two components, class expressions and declarations. To declare a class, you use the class keyword with the name of the class, this class name is "Rectangle".
>```js
>class Rectangle {
>  constructor(height, width) {
>    this.height = height;
>    this.width = width;
>  }
>}
>```
>  A class expression is another way to define a class. It can be accessed via the name property.
>```js
>let Rectangle = class {
>  constructor(height, width) {
>    this.height = height;
>    this.width = width;
>  }
>};
>console.log(Rectangle.name);
>```

References: [Variables](https://www.w3schools.com/whatis/whatis_js.asp)[1], 
[Functions](https://www.w3schools.com/js/js_function_definition.asp)[2],
[Printing](https://www.digitalocean.com/community/tutorials/how-to-write-your-first-javascript-program)[3],
[Equality Comparisons](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)[4],
[JavaScript](https://www.codecademy.com/resources/blog/java-vs-javascript/)[5], [Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)[6]

## Data Structures and Libraries

Data Structures [1]
> Some JavaScript data structures include: `Array`, `Queues`, `Linked List`, `Trees`, `Graphs`, `Hashtable / map`
>> Arrays
>>```js
>>const classes = ["SWE", "CS", "ECE"];
>>let x = cars[0];    // x = "SWE"
>>```


Libraries [2]
> These various libraries provide pre-written JavaScript code which makes common or complex tasks easy to do. Some benefits of libraries are: `Uniform interface for cross-browser compatible code`, `Higher levels of abstraction`, and `Frameworks`

References: [Data Structures](https://www.educative.io/blog/javascript-data-structures)[1], 
[Libraries](https://webplatform.github.io/docs/concepts/programming/javascript/libraries/)[2]

## Supported Paradigms
Object-Oriented Programming [1]
> JavaScript supports programs written as a collection of classes and objects that can be used for communication. 
>```js
>function createNewPerson(name) {
>  const obj = {};
>  obj.name = name;
>  obj.greeting = function() {
>    alert('Hi! I\'m ' + obj.name + '.');
>  };
>  return obj;
>}
>const grace = createNewPerson('Grace');
>grace.name;
>grace.greeting();
>```

Functional Programming [1]
> Functional programming uses reusable and predictable functions, that will always return the same output no matter how many times the function is called, making it less prone to errors.

Event-Driven Programming [1]
> Event-driven programming is a program in which the flow of a program is determined by events - user actions such as mouse clicks and key presses. Users wait for actions/input to continue in the program.

Asynchronous Functions [2]
> An asynchronous function is declared with the async keyword, and the await keyword is permitted within them. The async and await keywords enable asynchronous programming; when you await something that is async, it's not running on the main thread, meaning other things can occur at the same time.
>```js
>function resolveAfterASecond() {
>  return new Promise(resolve => {
>    setTimeout(() => {
>      resolve('grace');
>    }, 1000);
>  });
>}
>
>async function asyncCall() {
>  console.log('my name');
>  const result = await resolveAfterASecond();
>  console.log(result); // expected output: "grace"
>}
>
>asyncCall();
>```

References: [Paradigms](https://ageek.dev/js-paradigms)[1], [Async](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)[2]

## Under the Hood

JavaScript Engines [1]
> The JavaScript engine executes and compiles JavaScript from high-level code to machine-readable code. Every major browser has developed its own JS engine: Google's Chrome uses V8, Safari uses JavaScriptCore, and Firefox uses SpiderMonkey.

Just In Time Compilation [2]
> A common way of compiling the code is by performing ahead-of-time compilation; the code is transformed into machine code before the execution of your program during the compilation stage. This approach is used by many programming languages such as C++ `(gcc -c)`, and Java `(javac)`. To transform the code faster and more effectively for dynamic languages such as JavaScript, a new approach was created called Just-in-Time (JIT) compilation. It combines the best from interpretation and compilation. The program is not compiled all at once, it is compiled as it is executed.

First Class Functions [3]
> First-class functions in JavaScript are treated like any other variable. For example, in such a language, a function can be passed as an argument to other functions, can be returned by another function and can be assigned as a value to a variable.

References: [Engines](https://www.freecodecamp.org/news/javascript-under-the-hood-v8/)[1], [Just In Time](https://blog.bitsrc.io/the-jit-in-javascript-just-in-time-compiler-798b66e44143#:~:text=JIT%20stands%20for%20Just%20In,compilation%20is%20done%20during%20execution.)[2], [First Class](https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function)[3]

## Compare and Contrast
| JavaScript | Java |
| :---: | :---: |
| Javascript types are dynamic, meaning that a single variable may hold different data types at different points throughout the program | Java variables may only have one data type throughout the entire program | 
| JavaScript is interpreted directly by a browser in the syntax in which the code has been written | Java code is compiled into bytecode and run on Java Virtual Machine (javac ProgramName.java) |
| JavaScript is a dynamically typed programming language with less rigid syntax around declaring variables. You do not need to specify what type of data you're saving to a variable, variables may also be reassigned to values with different data types | Types must be specified in Java for variables, once you declare a variable as a particular type of data (like a String), it must remain such for its entire lifetime |
