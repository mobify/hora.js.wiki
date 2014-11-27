## 1.1. Installation

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam ac leo mollis, lacinia ex in, maximus mi. Integer pellentesque magna in nibh malesuada, eu porta nisi porta. Nullam id cursus lorem. Proin fringilla tempus finibus. Cras ac pulvinar nisi. Morbi viverra orci odio, at dictum nisi ullamcorper non. Curabitur in dictum dui. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Aliquam ultricies eros quis faucibus egestas. Pellentesque tempor sagittis risus et commodo. Donec nunc tellus, sodales venenatis cursus non, convallis vitae eros. Pellentesque ac orci dui. Nam nec pellentesque urna, et elementum est. Nullam feugiat volutpat est. Proin ut leo enim. Sed molestie augue vitae eleifend gravida.

Vivamus feugiat molestie libero quis condimentum. Donec ut nisl quam. Aenean nec augue eu sapien tincidunt iaculis a ac mauris. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Fusce varius, mauris ac accumsan bibendum, nisl nisl tincidunt tellus, nec viverra justo nulla quis tellus. Suspendisse dapibus interdum eros, et fringilla risus imperdiet et. Praesent lobortis orci orci, eget condimentum purus fermentum non. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.

Hora is used as a Bower component. It can be added to your bower.json like this:

```js
"hora": "mobify/hora"
```

Then run:

```cli
$ [sudo] bower install
```

Now lets create a shortcut for it in your `assets/js/ui/config.js` file by adding this:

```js
'hora': '../../../bower_components/hora/src/hora',
```

Include 'hora' in your `main.js` dependency list.
Now, include 'hora' into one of your main UI scripts and set it up like this:

```js
define([
    '$',
    'hora'
],
    function($, Hora) {
        Hora.setup();
        // Optionally call Hora.proxyClassicAnalytics();
...
```

## 1.2. Adding to Project

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam ac leo mollis, lacinia ex in, maximus mi. Integer pellentesque magna in nibh malesuada, eu porta nisi porta. Nullam id cursus lorem. Proin fringilla tempus finibus. Cras ac pulvinar nisi. Morbi viverra orci odio, at dictum nisi ullamcorper non. Curabitur in dictum dui. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Aliquam ultricies eros quis faucibus egestas. Pellentesque tempor sagittis risus et commodo. Donec nunc tellus, sodales venenatis cursus non, convallis vitae eros. Pellentesque ac orci dui. Nam nec pellentesque urna, et elementum est. Nullam feugiat volutpat est. Proin ut leo enim. Sed molestie augue vitae eleifend gravida.

Vivamus feugiat molestie libero quis condimentum. Donec ut nisl quam. Aenean nec augue eu sapien tincidunt iaculis a ac mauris. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Fusce varius, mauris ac accumsan bibendum, nisl nisl tincidunt tellus, nec viverra justo nulla quis tellus. Suspendisse dapibus interdum eros, et fringilla risus imperdiet et. Praesent lobortis orci orci, eget condimentum purus fermentum non. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.


## 1.3. Triggering Events

After we've setup Hora, we can begin requiring it into any of our UI scripts and sending events. See Chapter 2 for examples.

* [[Basic interactions|Interactions#21-basic-interactions]]
* [[Tracking carousel interactions|Interactions#22-tracking-carousel-interactions]]
* [[Tracking accordion interactions|Interactions#23-tracking-accordion-interactions]]

## 1.3. Supported Features

**Implicit tracking:**

* Re-orientation (landscape to portrait and visa-versa)
* Page fully scrolled to bottom

**Explicit tracking (requires programming):**

* Carousel first swipe (slide ID)
* Carousel viewed entirely
* Carousel slide clicked
* Carousel arrow control clicked
* Carousel loaded
* Carousel slide zoomed
* Sidebar navigation item clicked (up to 3 levels deep)
* Header search toggled
* Header minicart toggled
* Breadcrumb interacted with
* Back to top clicked
* Newsletter interacted with
* Footer interacted with
* Pagination interacted with
* Size guide opened
* Email to friend opened
* Email me back opened
* Color adjustments
* Quantity adjustments
* Size adjustments
* Reviews checked
* Sidebar opened/closed
* Accordion first clicked (item ID)
* Accordion viewed entirely
* Accordion items opened more than one at a time or not
* Add to bag (success and failure)
* Mini-Cart editing enabled/disabled
* Mini-Cart item quantity changed
* Mini-Cart item removed
* PLP filters toggled