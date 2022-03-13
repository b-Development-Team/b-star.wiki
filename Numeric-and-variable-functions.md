# Numeric & variable functions
## define
Sets the value of a variable. 
Ex. `[DEFINE Variable 7]`
## randint
Gives a random integer between the two values given. 
Ex. `[RANDINT 1 10]` -> `7`
## random
Gives a random number between the two values given.
Ex. `[RANDOM 1 10]` -> `5.368768928364526`
## time
Shows the seconds that have passed since January 1st 1970 unix time.
Ex. `[TIME]` -> `1647201195.1085777`
## var
Runs a defined variable. 
*Keep in mind this must be done in the same program, as it is not a global variable. Information about global variables can be found in **Metafunctions**.*
Ex. `[VAR Variable]`