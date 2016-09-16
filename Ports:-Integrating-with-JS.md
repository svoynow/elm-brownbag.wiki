If you want to communicate with JS outside of you Elm app (possibly to integrate with a 3rd party library such as Google Maps), Elm provides the `port` mechanism

There are two kinds of ports:

##### Inbound 
- data from external JS gets sent into your Elm app. When you declare an inbound port in your elm code, it has a type signature of
```elm
-- (a -> msg) -> Sub msg
-- so your declaration looks like this:
port intsFromJs : (List Int -> msg) -> Sub msg
```

  - `(a -> msg)` is a constructor for one of the members of your `Msg` type, so `a` is the type of the `payload` of that Msg
  - Don't worry too much about how it works at this point.
  - In order to hook up this `port` to our app, we need to add it to our `subscriptions`
```elm
type Msg 
  = FreshIntsFromJavascript (List Int)
-- etc.
     
subscriptions : Model -> Sub msg
subscriptions model = intsFromJs FreshIntsFromJavascript
```
  - Elm will automatically decode basic values coming from JS. It can handle Records, Ints, Floats, Bools, Lists and Tuples
  - On the JS side, you send data to this port like so:
```html
<div id="my-elm-app"></div>
<script src="myCompiledElm.js"></script>
<script>
    var node = document.getElementById('my-elm-app');
    var app = Elm.MyElmApp.embed(node);
    app.ports.intsFromJs([1,2,3,4])
</script>
```

##### Outbound

- sending data from your Elm app to external Javascript
- The signature for an outbound port:
```elm
a -> Cmd msg
```
- `a` is the type of the data you want to send through the port
```elm
-- an example
port intsToJs : List Int -> Cmd msg
```
- call this and return the result wherever else you would return a `Cmd` (i.e. from `init` or `update`)
- On the JS side
```html
<div id="my-elm-app"></div>
<script src="myCompiledElm.js"></script>
<script>
    var node = document.getElementById('my-elm-app');
    var app = Elm.MyElmApp.embed(node);
    app.ports.intsToJs.subscribe(function(data) {
      console.log("fresh ints from elm " + data);
    });
</script>
```