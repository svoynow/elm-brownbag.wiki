- Anonymous
```elm
\x -> x + 1
```
- Named
```elm
addOne : Int -> Int
addOne x = x + 1
```

- Even infix operators are _actually_ functions
```elm
> (+) 1 1 
2 : number
```
- You can define your own infix operators, but don't

- Jargon alert! (_eta reduction_)
```elm
> addOne x = (+) 1 x
<function> : number -> number
> addOne 4
5 : number
> addOne = (+) 1
<function> : number -> number
> addOne 4
5 : number
```
IOW:
`addOne x = (+) 1 x` and `addOne = (+) 1` are equivalent
