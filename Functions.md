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
