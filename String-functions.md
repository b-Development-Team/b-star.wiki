These are the functions that take in sequences of characters (strings) in as input.
### Examples:
1. `[j 10]` -> `jjjjjjjjjj`
2. `[CONCAT "Aw" " beans"]` -> `Aw beans`
3. `[LENGTH "AAAAAAAAAAAAAAAAAAAAAAAAA"]` -> `25`

woah letters
## choosechar
Chooses a random character from a string.
Ex. `[CHOOSECHAR "abcdefgh12345"]`-> `h`
## concat
Puts two or more strings together. 
Ex. `[CONCAT "ja" "ja"]` -> `jaja`
## j
the best command. Outputs "j" as many times as the number you send next.
[image](https://user-images.githubusercontent.com/49661996/158074690-36d13a07-5954-45b2-b1f9-89b079427d0e.png)

👍
## length
Tells you the length of a specified string.
Ex. `[LENGTH "jjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjj"]` -> `250`
## repeat
Repeats the given string the specified amount of times.
Ex. `[REPEAT "please send help I am locked in Infernos basement " 2]`-> `please send help I am locked in Infernos basement please send help I am locked in Infernos basement`
## replace
Replaces a string within a given string with another string.
Ex. `[REPLACE "please send help I am locked in Infernos basement" "please send help" "yay"]`-> `yay I am locked in Infernos basement`
## slice
Sends the portion of a string inbetween the 2 specified character positions.
Ex. `[SLICE "please send help I am locked in Infernos basement" 17 49]`-> `I am locked in Infernos basement`