- Lists are typed, can only contain elements of the same type.
- Think linked list, good for recursion / mapping / folding, not so much for random access
- Syntactic sugar for constructing literals ([])
```elm
> [1,2,3,4]
[1,2,3,4] : List number
> ['a', 'b']
['a','b'] : List Char
> [[1,2],[3,4]]
[[1,2],[3,4]] : List (List number)
```
- There's an operator for adding an item to the head
```elm
> 1 :: [2,3,4]
[1,2,3,4] : List number
```
- And a whole [library](http://package.elm-lang.org/packages/elm-lang/core/latest/List) of the usual functional goodies for lists
