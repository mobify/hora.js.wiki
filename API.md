## Hora.init

Initializes Hora and and sets up implicitly tracked events (eg. `Hora.orientation.change()`, `Hora.scroll.bottom(document)`).

## Hora.send

Primary method for sending events through to Mobify Analytics.

## Hora.carousel

Container providing methods for sending carousel events.

### Hora.carousel.load

Hora.carousel.load(title, totalSlides)  ⇒ null

Traverse upwards from the current element to find the first element that matches the selector. If context node is given, consider only elements that are its descendants. This method is similar to parents(selector), but it only returns the first ancestor matched.

If a Zepto collection or element is given, the resulting element will have to match one of the given elements instead of a selector.

```js
var input = $('input[type=text]')
input.closest('form')
```


### Hora.carousel.swipe

Hora.carousel.swipe(title, currentSlide)  ⇒ null

Traverse upwards from the current element to find the first element that matches the selector. If context node is given, consider only elements that are its descendants. This method is similar to parents(selector), but it only returns the first ancestor matched.

If a Zepto collection or element is given, the resulting element will have to match one of the given elements instead of a selector.

```js
var input = $('input[type=text]')
input.closest('form')
```