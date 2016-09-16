If you want to communicate with JS outside of you Elm app (possibly to integrate with a 3rd party library such as Google Maps), Elm provides the `port` mechanism

There are two kinds of ports
  
- **inbound** - where data from external JS gets sent into your Elm app. When you declare an inbound port in your elm code, it has a type signature of
```elm
-- (a -> msg) -> Sub msg
-- so your declaration looks like this:
port IntsFromJs : (List Int -> msg) -> Sub msg
```

  - `(a -> msg)` is a constructor for one of the members of your `Msg` type, so `a` is the type of the `payload` of that Msg
  - Elm will automatically decode basic values coming from JS. It can handle Records, Ints, Floats, Bools, Lists and Tuples
  - Then you can send data to this port from JS on the page in which you have embedded your Elm app
```html
```