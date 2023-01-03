## func
Creates a function that can be reused in your tag.

`[FUNC (name: string) (arguments: array) (code: function)]

Example code:
```scala
> [FUNC root [ARRAY "number"] [POW [VAR number] 0.5]]
> [root 144]

12.0
```

## global define
Sets a global variable, that can only be edited by your tags. Acts the same as

## global var
Gets a global variable

## import
Imports all functions in a tag. In the example, B* is importing a tag named `root`, which contains the function called `root`.
```scala
> [IMPORT root] [root 144]

12.0
```

## username
Gets the Discord Username (Not Nickname) of the user who used the command
```scala
> [USERNAME]

Zelo101
```

## userid
Gets the User ID of the user who used the command

```scala
> [USERID]

262343010916892673
```