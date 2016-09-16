- Compile your main module with ```elm-make MyElmApp.elm --output myCompiledElm.js```
- In a real world scenario you would have set up your frontend dev tooling (brunch, webpack, gulp etc.) to do this for you automatically
- You can include the resulting javascript file in your HTML in the normal way
- The basic way to embed your Elm app on a page is this:
```html
<div id="my-elm-app"></div>
<script src="myCompiledElm.js"></script>
<script>
    var node = document.getElementById('my-elm-app');
    var app = Elm.MyElmApp.embed(node);
</script>
```