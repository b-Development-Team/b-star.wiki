These are the functions that take in sequences of characters (strings) in as input.

woah letters
## choosechar
Chooses a random character from a string.
```scala
> [CHOOSECHAR "abcdefgh12345"]

h

> [LOOP 10 [CHOOSECHAR "abcdefgh12345"]]

['1', 'e', '4', 'd', 'c', 'g', 'g', 'e', 'h', 'f']
```
## concat
Puts two or more strings together.
```scala
> [CONCAT "ja" "ja"]

jaja
```
## j
the best command. Outputs "j" as many times as the number you send next.

[[https://user-images.githubusercontent.com/49661996/158074690-36d13a07-5954-45b2-b1f9-89b079427d0e.png]]

👍
## length
Tells you the length of a specified string.
```scala
> [LENGTH "jjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjj"]

250
```
## repeat
Repeats the given string the specified amount of times.
```scala
> [REPEAT "please send help I am locked in Infernos basement " 2]

please send help I am locked in Infernos basement please send help I am locked in Infernos basement
```
## replace
Replaces a string within a given string with another string.
```scala
> [REPLACE "please send help I am locked in Infernos basement" "please send help" "yay"]

yay I am locked in Infernos basement
```
## slice
Sends the portion of a string inbetween the 2 specified character positions.
```scala
> [SLICE "please send help I am locked in Infernos basement" 17 49]

I am locked in Infernos basement
```