# North
Like Forth, but in Nim

North is a minimalist programming language, based on the [concatenative](https://en.wikipedia.org/wiki/Concatenative_programming_language)
and [stack oriented](https://en.wikipedia.org/wiki/Stack-oriented_programming) paradigms,
inspired by [Forth](https://en.wikipedia.org/wiki/Forth_(programming_language)),
[Factor](https://en.wikipedia.org/wiki/Factor_(programming_language))
and [Joy](https://en.wikipedia.org/wiki/Joy_(programming_language))

```Factor
: div-3 3 mod 0 = dup ;
: print-fizz Fizz . ;
: fizz? [div-3] [print-fizz] [] if ;

: div-5 5 mod 0 = dup ;
: print-buzz Buzz . ;
: buzz? [div-5] [print-buzz] [] if ;

: fizz-buzz? i dup fizz? swap buzz? or invert ;

: print-index i . ;
: print-fb [fizz-buzz?] [print-index] [] if ;
: do-fizz-buzz 25 [i] [print-fb] loop ;

do-fizz-buzz
```

```Factor
0 dup . 1 dup .

: fib-step dup rot + dup . ;
: fibonacci 50 [i] [fib-step] loop ;

fibonacci
```

## Links

- https://skilldrick.github.io/easyforth/
- https://wiki.c2.com/?ForthLanguage
