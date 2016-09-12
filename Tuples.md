- Useful as a fixed size container for a small number of heterogeneous items (i.e returning two values from a function)
- Larger than three items is probably a code smell
- Syntactic sugar ()
```elm
> (1, 'a', "foo")
(1,'a',"foo") : ( number, Char, String )
```
- Alternatively
```elm
> (,) 1 "foo"
(1,"foo") : ( number, String )
> (,,) 1 "foo" "bar"
(1,"foo","bar") : ( number, String, String )
```
_Don't worry about it, this will make more sense when we learn about defining our own types_