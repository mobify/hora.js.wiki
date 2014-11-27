## 1.1. Installation

Hora is used as a Bower component. It can be added to your bower.json like this:

```js
"hora": "mobify/hora"
```

Then run:

```cli
$ [sudo] bower install
```

## 1.2. Adding to Project

Now that you've installed Hora, lets create a shortcut for it in your `assets/js/ui/config.js` file by adding this:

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

## 1.3. Triggering Events

After we've setup Hora, we can begin requiring it into any of our UI scripts and sending events. See [[Chapter 2|Interactions]] for examples.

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