## Introduction
> Racket is a dialect of Lisp and a descendant of the Scheme programming language. Racket’s main tools are racket, the core compiler, interpreter, and run-time system; and DrRacket, the programming environment. This journal is an overview of Racket's syntax & semantics, data structures & libraries, supported paradigms, under the hood, and my view on the language. [1]

References: [Welcome to Racket](https://docs.racket-lang.org/guide/intro.html) [1]

## Syntax and Semantics
> Variables
>> Uses keyword `define`
>> ```racket
>>(define some-var 5)
>>some-var ; => 5
>>```
>>
> Comments
>>```racket
>>;;; Comments
>>; Single line comments start with a semicolon
>>#| Block comments
>>   can span multiple lines and...
>>    #|
>>       they can be nested!
>>    |#
>>|#
>>```
>>
>Functions
>> Functions in Racket can be created using the `define` keyword, but you can also create a function with the keyword lambda.
>>```racket
>>;; Use `lambda' to create functions.
>>;; A function always returns the value of its last expression
>>(lambda () "Hello World") ; => #<procedure>
>>;; Can also use a unicode `λ'
>>(λ () "Hello World")     ; => same function
>>
> Loops
>> For loops allows iteration over many other kinds of sequences: lists, vectors, strings, sets, hash tables, etc...
>>```racket
>> (for ([i (in-list '(l i s t))])
>>  (displayln i))
>>```
>>
>> Looping can also be  done through (tail-) recursion
>>```racket
>>(define (loop I)
>>  (when (< i 10)
>>    (printf "i=~a\n" I)
>>    (loop (add1 I))))
>>(loop 5) ; => i=5, i=6, ...
>>```
>>

References: [Racket](https://learnxinyminutes.com/docs/racket/)

## Data Structures and Libraries
Primitive Values [1]
> Numbers
>> Literals: integer 1, rational  1/2,  complex 1+2i, floating 3.14, double 6.02e+23 hex #x29, octal #o32, binary #b010101
>>```racket
>>;;; Numbers
>>9999999999999999999999 ; integers
>>#b111                  ; binary => 7
>>#o111                  ; octal => 73
>>#x111                  ; hexadecimal => 273
>>3.14                   ; reals
>>6.02e+23
>>1/2                    ; rationals
>>1+2i                   ; complex numbers
>>```
>>
>> Arithmetic: +, - , *, /, quotient, remainder, modulo, add1, sub1, max, min,round, floor, ceiling, sqrt, expt, log, sin
>>```racket
>>(+ 1 1)  ; => 2
>>(- 8 1)  ; => 7
>>(* 10 2) ; => 20
>>(expt 2 3) ; => 8
>>(quotient 5 2) ; => 2
>>(remainder 5 2) ; => 1
>>(/ 35 5) ; => 7
>>(/ 1 3) ; => 1/3
>>(exact->inexact 1/3) ; => 0.3333333333333333
>>(+ 1+2i  2-3i) ; => 3-1i
>>```
>>
>> Compare: =, <, <=, >, >=
>>
>> Bitwise: bitwise-ior, bitwise-and, bitwise-xor, bitwise-not, arithmetic-shift, integer-length
>>
>> Format: number->string, string->number, real->decimal-string
>
> Strings 
>> Create: ake-string string string-append build-string string-join
>>
>> Observe: string-length string-ref substring string-split in-string
>>
>> Modify: string-downcase string-upcase string-trim
>>
>> Regexp: #rx"a|b", #rx"^c(a|d)+r$", regexp-quote, regexp-match, regexp-split, regexp-replace, regexp-replace*
>
Data [1]
> Lists
>> Racket is a dialect of the language Lisp, whose name originally stood for “LISt Processor.” The built-in list datatype remains a prominent >>feature of the language. The list function takes any number of values and returns a list containing the values.
>>
>> Create: empty list list* build-list for/list
>>
>> Observe: empty? list? pair? length list-ref member count argmin argmax
>>
>> Use: append reverse map andmap ormap foldr in-list
>>
>> Modify: filter remove ... sort take drop split-at partition remove-duplicates shuffle
>>
>> Match Pattern: (list a b c) (list* a b more) (list top more ...)
>
> Vector
>> A vector is a fixed-length array with constant-time access and update of the vector slots, which are numbered from 0 to one less than the >> number of slots in the vector.
>>
>> Create: build-vector vector make-vector list->vector
>>
>> Observe: vector? vector-length vector-ref in-vector
>>
>> Modify: vector-set! vector-fill! vector-copy! vector-map!
>>
>> Match Pattern: (vector x y z) (vector x y calabi–yau ...)
>>
> Streams
>> A stream is a kind of sequence that supports functional iteration via stream-first and stream-rest.
>>
>> Create: stream stream* empty-stream
>>
>> Observe: stream-empty? stream-first stream-rest in-stream
>>
> Immutable Hash
>> A hash table (or simply hash) maps each of its keys to a single value. Immutable hash tables support effectively constant-time access and update, just like mutable hash tables; the constant on immutable operations are usually larger.
>>
>> Create: hash hasheq
>>
>> Observe: hash? hash-ref hash-has-key? hash-count in-hash in-hash-keys in-hash-values
>>
>> Modify: hash-set hash-update hash-remove
>
> Mutable Hash
>> A hash table (or simply hash) maps each of its keys to a single value.
>>
>> Create: make-hash make-hasheq
>>
>> Observe: hash? hash-ref hash-has-key? hash-count in-hash in-hash-keys in-hash-values
>>
>> Modify: hash-set! hash-ref! hash-update! hash-remove!
>
References: [Racket Cheat Sheet](https://docs.racket-lang.org/racket-cheat/index.html) [1] 

## Supported Paradigms
> Functional Programming [1]
>> Racket treats functions, variables and numbers in a way very similar to math, which makes
>> comprehending program behaviour easier for novice programmers.
>
> Imperative Programming [2]
>> Typed Racket supports mutable states, it typically computes by repeatedly modifying or mutating values and variables. 
>> Although Racket does support this type of paradigm, its deemphasized as it is usually used for its functional programming paradigm. 
> 
> Logic Programming [3]
>> This type of paradigm is based on formal logic. The code is written in the form of clauses. In Racket, it is an embedding of `Prolog-style` logic programming. It allows the usage of Prolog-style and conventional Racket code fragments to work alongside each other.  
>
> Meta Programming [4]
>> Metaprogramming is a programming technique that allows computer programs to treat other programs as data. This allows programmers to 
>> reduce to minimize the lines of code needed and reduce development time. Racket allows robust macros with syntax-parse and syntax 
>> classes.  
>
> Modular Programming [5]
>> A type of software design technique that emphasizes separating functionalities of a program into independent, interchangeable modules 
>> that contain all the necessary functions or methods. In Racket, you are allowed to "import" other modules by using the require keyword.
>>```racket
>>(module module-name expander
>>   other-expressions
>>   to-expand
>>   and-evaluate ...)
>>```
> 
> Object-Oriented Programming [6]
>> A type of programming model that organizes software design around data, or objects, rather than functions and logic. Racket supports the 
>> ability to create classes, with a collection of fields, methods, values and expressions and so on. Initialization of the variables are 
>> bound to the initialization arguments.  
>>```racket
>> (class object%
>>  (init size)                ; initialization argument
>>  (define current-size size) ; field
>>  (super-new)                ; superclass initialization
>>  (define/public (get-size)
>>    current-size)
>>  (define/public (grow amt)
>>    (set! current-size (+ amt current-size)))
>>  (define/public (eat other-fish)
>>    (grow (send other-fish get-size))))
>> ;The size initialization argument must be supplied via a named argument when instantiating the class through the new form:
>> (new (class object% (init size) ....) [size 10])
>> ```
>
> Reflective Programming [7]
>> Reflective programming is the ability for a process to examine, introspect, and modify its own structure and behaviour. Racket is a 
>> dynamic language, that allows facilities for loading, compiling and even constructing new code at run time.

References: [Functional](https://bootstrapworld.org/blog/software/FunctionalLanguages.shtml) [1], [Imperative](http://people.cs.uchicago.edu/~adamshaw/cmsc15100-2017/typed-racket-guide/part-11.html) [2], [Logic](https://docs.racket-lang.org/racklog/) [3], [Meta](https://docs.racket-lang.org/syntax/stxparse-intro.html) [4], [Modular](https://docs.racket-lang.org/guide/module-basics.html) [5], [Object Oriented](https://docs.racket-lang.org/reference/mzlib_class.html) [6], [Reflective](https://docs.racket-lang.org/guide/reflection.html) [7]

## Under the Hood
> Pass By Value [1]
>> Racket is pass-by-value as it is mainly a functional programming language, which usually passes parameters by value and not references. 
>> When a copy of the actual parameter's values are made and is passed into the function call are two independent values. When the parameter >> of the callee is modified, the values in the caller are not. 
>
> Racket has two main implementations: [2]
>>The `CS` implementation is the default implementation as of Racket version 8.0. This variant is called “CS” because it uses Chez Scheme as >>its core compiler and runtime system. The CS implementation typically provides the best performance for Racket programs. Compiled Racket >> CS code in a ".zo" file normally contains machine code that is specific to an operating system and architecture.
>>
>> The `BC` implementation was the default implementation up until version 7.9. The “BC” label stands for “before Chez” or “bytecode.” 
>> Compiled Racket BC code in a ".zo" file normally contains platform-independent bytecode that is further compiled to machine code “just in >> time” as the code is loaded.
>>
> Memory [3]
>> Racket uses both malloc and allocation functions provided by a garbage collector. Foreign-function and embedding/extension C code may use >> either allocation method, keeping in mind that pointers to garbage-collectable blocks in malloced memory are invisible (i.e., such 
>> pointers will not prevent the block from being garbage-collected).



References: [Racket](https://github-wiki-see.page/m/CS2613-FA2021/journal-entries-Elliot-Chin/wiki/Racket-%3A-Supporting-Paradigms) [1], [Implementations](https://docs.racket-lang.org/reference/implementations.html#%28tech._bc%29) [2], [Memory](https://docs.racket-lang.org/inside/im_memoryalloc.html) [3]


## Pros and Cons

|Pros|Cons|
|:---:|:---:|
|Learning a new language that was unlike any previous languages I have learned, this made me focus more on the planning as opposed to jumping straight into coding|Was very different from any language I have learned before which made it feel like I was new to coding as I could not really draw from prior knowledge|
|Good documentation|Not many useful examples on the web|

Overall I found this language very challenging to learn, if this was the first language I was taught, I would probably have dropped out of school. This was unlike any language I have seen and it made me feel like I was new to coding again. Although there was good documentation for this language, I am more of a person who learns by examples, and there were not many useful examples that I could find. I am glad I can say I learned Racket and I would be interested to do more with Racket if I took a class where it was taught by someone else, not self-taught!

