## B* Starter Guide
last updated 28/12/2022

Welcome to the B* Starter Guide! B* is a programming language that is used in TBOTC's tag system. A **tag** is a user-made command [...]

If you already know B++, check out the [changelog](), and Chapters 3, 5 and 7.

## 0. Let's Run

To run B* code, type `tc/bstar run` following your code. Your code can either be a message or a text file!

## 1. Hello, world!

Hello world is actually very simple, all you have to do is type:

```scala
Hello, World!
```

like B++, B* effectively echos any strings given to it! Unforunately, this also means the example does not teach you anything about B*! So, lets create a more advanced "Hello, World!" using functions!

## 2. How functions work

Think of a function as a machine that takes an input, changes said input then outputs the manipulated input.
Take the function `[REPEAT]`. In this instance, the machine would repeat something a given amount of times.

All functions require inputs called **parameters**. For example, `[REPEAT]` has the parameters `string` & `amount`. Some functions have optional parameters, and some even have infinite parameters (`[CONCAT]` for example!)

Functions can be **nested**, to create more complex programs.
This is a fundamental concept in functional programming. In the computer science realm, B* is a [Lazy language](https://en.wikipedia.org/wiki/Lazy_evaluation).

Here is an example of a nested function:

```scala
[REPEAT [CONCAT "Hello, " "World!" " "] 10]
```

This would first concatenate the three strings `"Hello, "`, `"World!"` and `" "` to `"Hello, World! "`

_Notice how I've added a space to the end of the concatenated string. This is so that there will be a space between every repeated "Hello, World!"._

The string `"Hello, World! "` will then be repeated `10` times to give the output:

```scala
Hello, World! Hello, World! Hello, World! Hello, World! Hello, World! Hello, World! Hello, World! Hello, World! Hello, World! Hello, World!
```

🤔 _Notice how the space at the end was cut off. B* automatically trims any spaces at the start or end of the output. This is only done at the end of the program, not during._

## 3. Types

The type of data you input to a function can change the way the function works.
| Type | Example |
|--|--|
| string | `"Hello World!"` |
| integer | `63467575` |
| float | `4.1274` |
| array | `{1, 2, 3, 4, 5}` |
| function | `[REPEAT "Hello!" 10]` |

Some functions will always output to a specific type, and this will be addressed in the documentation. For example, `[DIV]` will always output a `float`.

There are functions for each of these types that allow you to convert data to that type. Arrays start from 0.

## 4. Globals
After a tag runs, all variables created will be deleted. But what if you wanted a variable to stay? This is where global variables come in. These variables will stay even after running, and can be read by other tags!
To define a global variable, use `[GLOBAL DEFINE]`. To read a global variable, use `[GLOBAL VAR]` They both act the same as it's regular counterparts.

Everyone's tags can read all global variables, but only the owners tags can edit them.


⚠️ **Currently you can only use the [GLOBAL] function up to 50 times when a tag runs (this is temporary)**

## 5. Making your own function! (WIP)
You can create your own functions using the `[FUNCTION]` function...
Let's say we want to create a function that gets the square root of a number.

We can do this:
```scala
[FUNCTION root {"number"} [POW [VAR number] 0.5]]
```

## 6. Starting an argument (WIP)
Arguments let users give inputs for your tag! Ok so, I want to make a tag called `e` that repeats 'e' an X number of times based on input by the user

To do this, we can use `[ARGS]`.

## 7. Importing functions
Lets say there is a tag called `root`, which has the code in the previous Chapter 5. How could I access that function without re-inventing the wheel?
This is where `[IMPORT]` comes in. It can import any `[FUNCTION]` from a tag. To import `root`, we just have to do`[IMPORT root]`
at the start of our code, and now we can freely use it just like any other function!

Be aware, importing a tag will import every function!

## 8. Publishing your tag
Here are some helpful commands on publishing your tag!
| Command | Description |
|--|--|
| tc/bstar run [code (or a file)]| Runs B* code. |
| tc/bstar create [name] [code (or a file)]| Creates a tag. |
| tc/bstar edit [name] [code (or a file)]| Edits a tag you've made. |
| tc/bstar info | Gives a list of most-used tags! |
| tc/bstar info [name] | Gives statistics on a tag, including its code. |
| tc/bstar delete | Deletes a tag you've made. There is no confirmation! |