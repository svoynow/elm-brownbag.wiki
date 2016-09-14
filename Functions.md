- **Anonymous**
```elm
\x -> x + 1
```
as in most languages, these are mostly used to inline callbacks and for simple maps / folds / filters e.g.
```elm
List.filter (\x -> x % 7 == 0) [1..100]
```
- **Named**
```elm
addOne : Int -> Int
addOne x = x + 1
```
any actual program is made up largely of these.
- Even **infix** operators are _actually_ functions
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

##### Function signatures and partial application
- for example, from the standard String library:
```elm
append : String -> String -> String
```
read as _takes a String and a String and returns a String_
```elm
repeat : Int -> String -> String
```
read as _takes an Int and a String and returns a String_

The reason why there is no syntactic distinction between arguments and return values is because of _partial application_

IOW, it is more correct to say: _repeat takes an Int and returns a function from String to String_
```elm
> import String exposing (repeat)
> repeat
<function:repeat> : Int -> String -> String
> repeat 10
<function> : String -> String
> repeatTenTimes = repeat 10
<function> : String -> String
> repeatTenTimes "ha"
"hahahahahahahahahaha" : String
```
Notice the argument for in `repeatTenTimes` is implicit (eta reduction again!)

##### Let Bindings
-- the keywords `let` and `in` are how we create local variable bindings
```elm
multiplier x =
  let
    z = 10
    multiplyByZ = (*) z
  in 
    multiplyByZ x
```
- a `let` block is an expression that evaluates to the value of the expression after the `in`
- variables defined in the `let` block are in scope after they are defined in the `let` section and in the `in`
- Used mostly for readability and to prevent cluttering the module namespace.