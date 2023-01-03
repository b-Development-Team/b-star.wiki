# Control flow
## compare
Determines if a given statement is true.

`[COMPARE (num1: number) (check: operator) (num2: number)]`  
`operator is a string of larger-than (>), smaller-than (<), larger-or-equal-to (>=), smaller-or-equal-to (<=), equal-to (= or ==), or not-equal-to (!=)`

Example code:
```scala
[COMPARE 3 == 3]

> true

[COMPARE 5 == 3]

> false

```
## if
Takes in 3 arguments. If the first argument's requirements are filled, the second argument is run. If not, the third argument is run.
```scala
[IF [COMPARE 7 == 3] [USERNAME] "no, 7 is not equivalent to 3"]
> "no, 7 is not equivalent to 3"

[IF [COMPARE 3 == 3] [USERNAME] "no, 3 is not equivalent to 3"]
> "Infernity"
```
## loop
Takes in code as an argument, and then repeats it 'X' times.
```scala
> [LOOP 10 [CHOOSECHAR "abcdefgh12345"]]

['1', 'e', '4', 'd', 'c', 'g', 'g', 'e', 'h', 'f']
```
## try
Tries to run code. If the code returns an error, it runs the second argument given.
```scala
> [TRY [MATH 0 / 0] "hello"]

"hello"
```
## while
Runs the second argument repeatedly until the first argument is false.
```scala
> [DEFINE child 0] [WHILE [COMPARE [VAR child] < 10] [DEFINE child [ADD [VAR child] 1]]] "help i am in the basement "]

"help i am in the basement help i am in the basement help i am in the basement help i am in the basement help i am in the basement help i am in the basement help i am in the basement help i am in the basement help i am in the basement help i am in the basement "
```