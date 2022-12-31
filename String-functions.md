These are the functions that take in sequences of characters (strings) in as input.
## choosechar
Chooses a random character from a string.

`[CHOOSECHAR (characters: string)]`

Example code:
```scala
[CHOOSECHAR "abcdefgh12345"]
> h

[LOOP 10 [CHOOSECHAR "abcdefgh12345"]]
> ['1', 'e', '4', 'd', 'c', 'g', 'g', 'e', 'h', 'f']
```
## concat
Puts one or more strings together.

`[CONCAT (string1: string) (string2: optional string) (string3: optional string)... etc]`

Example code:
```scala
[CONCAT "ja" "ja"]
> jaja
```
## j
Objectively the best command. Outputs "j" as many times as the number you send next.

`[J (amount: int (1-250))]`

Example code:
```scala
[J 3]
> jjj
```
## length
Tells you the length of a specified string.

`[LENGTH (base: string)]`

Example code:
```scala
[LENGTH "jjj"]
> 3
```
## repeat
Repeats the given string the specified amount of times.

`[REPEAT (base: string) (times: integer)]`

Example code:
```scala
[REPEAT "abc" 2]
> abcabc
```
## replace
Replaces a string within a given string with another string.  
Replaces all instances at once, not just the first one.

`[REPLACE (base: string) (replace: string) (replace with: string)]`

```scala
[REPLACE "please send help I am locked in Infernos basement" "please send help" "yay"]
> yay I am locked in Infernos basement
```
## slice
Sends the portion of a string in between the two specified character positions, or cuts an array between the two indexes.  
Does not include the end character.

`[SLICE (base: string) (start: int) (stop: int) (step: int)]`

```scala
[SLICE "abcdefghijk" 2 5 2]

> ceg
```