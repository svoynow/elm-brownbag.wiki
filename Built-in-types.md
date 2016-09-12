##### String
```elm
> "Yo"
"Yo" : String
```
##### Char
```elm
> 'a'
'a' : Char
```
##### Bool
```elm
> True
True : Bool
```
##### Float
```elm
> 4.25
4.25 : Float
```
##### Int
```elm
> 12
12 : number
```
Wait, what?

- Short answer, don't worry about it. 
- Long answer, look up typeclasses. Elm has a few built-in ones but you can't define your own. Essentially, the compiler doesn't need to decide if that's an Int or a Float yet, so it doesn't but..
```elm
> 12 % 10
2 : Int
```