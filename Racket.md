## Introduction
## Syntax and Semantics
## Data Structures and Libraries
Primitive Values [1]
> Numbers
>> Literals: integer 1, rational  1/2,  complex 1+2i, floating 3.14, double 6.02e+23 hex #x29, octal #o32, binary #b010101
>>
>> Arithmetic: +, - , *, /, quotient, remainder, modulo, add1, sub1, max, min,round, floor, ceiling, sqrt, expt, log, sin
>>
>> Compare: =, <, <=, >, >=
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
> Other
>> Booleans: #t #f not equal?
>>
>> Characters: #\a #\tab #\λ char? char->integer integer->char char<=? ... char-alphabetic? ...
>>
>> Undefined: undefined
>
Data [1]
> Lists
>> Create: empty list list* build-list for/list
>> Observe: empty? list? pair? length list-ref member count argmin argmax
>> Use: append reverse map andmap ormap foldr in-list
>> Modify: filter remove ... sort take drop split-at partition remove-duplicates shuffle
>> Match Pattern: (list a b c) (list* a b more) (list top more ...)
>
> Vector
>> Create: build-vector vector make-vector list->vector
>> Observe: vector? vector-length vector-ref in-vector
>> Modify: vector-set! vector-fill! vector-copy! vector-map!
>> Match Pattern: (vector x y z) (vector x y calabi–yau ...)
> Streams
>> Create: stream stream* empty-stream
>> Observe: stream-empty? stream-first stream-rest in-stream
> Immutable Hash
>> Create: hash hasheq
>> Observe: hash? hash-ref hash-has-key? hash-count in-hash in-hash-keys in-hash-values
>> Modify: hash-set hash-update hash-remove
>
> Mutable Hash
>> Create: make-hash make-hasheq
>> Observe: hash? hash-ref hash-has-key? hash-count in-hash in-hash-keys in-hash-values
>> Modify: hash-set! hash-ref! hash-update! hash-remove!
>
References: [Racket Cheat Sheet](https://docs.racket-lang.org/racket-cheat/index.html) [1], 

## Supported Paradigms
## Under the Hood
## Compare and Contrast