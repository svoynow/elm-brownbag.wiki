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
- As you can see lists are parameterized
```elm
> []
[] : List a
```
- `a` is a type variable (more about this later). 
- And a whole [library](http://package.elm-lang.org/packages/elm-lang/core/latest/List) of the usual functional goodies for lists
- example: `filter: (a -> Bool) -> List a -> List a`


