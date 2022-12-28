## args
An array of arguments inputted by the user.
```
Format: [ARGS n]
--> n: must be an integer or blank.
```
```scala
(in this example, the user runs b/tag example 2 hello 101)

> [ARGS]
[2, "hello", 101]

> [ARGS 1]
"hello"
```
## array
Creates an array.
```
Format: [ARGS i1 i2 i3...]
--> i: can be anything
```
```scala
> [ARRAY 2 "hello" 101]
[2, "hello", 101]
```
## choose
Randomly chooses a item inside an array, a character from a string, or from one of multiple items.
```
Format: [CHOOSE a] / [CHOOSE i1 i2 i3...]
--> a: must be a string or an array.
--> i: can be anything
```
```scala
> [CHOOSE [ARRAY 2 "hello" 101]]
"hello"

> [CHOOSE "hello"]
"e"

> [LOOP 10 [CHOOSE [ARRAY 2 "hello" 101]]]
["hello", 2, 101, "hello", 2, 101, 2, 101, 101, "hello"]
```
## find
(WIP)
## index
Get an item inside an array at a certain index
```scala
> [INDEX [ARRAY 2 "hello" 101] 0]
2

> [INDEX [ARRAY 2 "hello" 101] 1]
"hello"

```

You can also use negative numbers:
```scala
> [INDEX [ARRAY 2 "hello" 101] -1]
101
```
## split
Split a string into an array with a specified separator.
```scala
> [SPLIT "abacaba" "b"]
["a", "aca", "a"] 
```
## join
(WIP)
## joinall
(WIP)
## map
Iterates over an array. `map.iterator` is set for each element in the array.
```scala
> [MAP [ADD [VAR map.iterator] 5] [ARRAY 1 2 3]]
[7, 8, 9]
```