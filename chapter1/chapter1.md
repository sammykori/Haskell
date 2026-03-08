# Introduction

What is a functional programming language?

- Functional programming is a style of programming where the basic method of computation is the application of functions to arguments

Example

--- bash
int total = 0;
for (int i = 1; i <= 10; i++)
total = total + 1

---

---bash
sum [1..10]

---

## Historical Background

IN 1930s

Alonzo Church develops the lambda calculus, a simple but powerful theory of functions.

Turing machines capture an imperative model of computation. While lamda calculus capture a functional model of computation.
Turing and Lambda are equivalent. Whatever you can do in one you can do in the other.

Alonzo was Alan Turings PHD supervisor.

IN 1950s
John McCarthy develops Lisp, the first functional languagge, but retains variable assignment

IN 1960s
Peter Landin develops ISWIM (If you see what I mean), the first pure functional programming language.

IN 1970s
John Backus devlops FP, which emphasizes High order functions and reasoning about programs. also invented FORTRAN

Robin Milner and others developed ML

Davide Turner devlops a number of lazy functional languages

IN 1987
An international committee starts the development of Haskell, a standard lazy functional language

IN 1990s
Phil Wadler and others develop

IN 2003 - 2010s
Haskell is now more standardized,

## List

[] -> empty list
[1] -> singleton list
++ -> concatenation for list
: -> append single value to list

[1,2,3]++[4,5] = [1,2,3,4,5]
1:[2,3] = [1,2,3]

### Example

f [] = []
f (x:xs)
| -> such that
[a | a <- xs, a <= x] => we are building a list of all values a such that a is drawn from all values xs, which are less than or equal to 3
