### Hora.init

Initializes Hora and and sets up implicitly tracked events (eg. `Hora.orientation.change()`, `Hora.scroll.bottom(document)`).

```js
Hora.init();
```

### Hora.send

> Hora.send(N1 ... Nx)
Primary method for sending events through to Mobify Analytics.

```js
Hora.send('Carousel - ' + title, 'swipe', 'Slide #' + currentSlide);
Hora.send('Carousel - ' + title, 'load', totalSlides + '', NON_INTERACTION);
Hora.send('Orientation Change', data, NON_INTERACTION);
```

### Hora.proxyClassicAnalytics

> Hora.proxyClassicAnalytics()  ⇒ null

Will capture classic Google Analytics calls and send them as custom events in Google Analytics.

```js
Hora.proxyClassicAnalytics();
```

### Hora.proxyUniversalAnalytics

> Hora.proxyUniversalAnalytics()  ⇒ null

Will capture Universal Google Analytics calls and send them as custom events in Google Analytics. Primarily useful for proxying transaction events to Mobify.

**Note:** We only allow the following events: require, provide, send, ec:setAction, ec:addProduct

```js
Hora.proxyUniversalAnalytics();
```

### Hora.orientation

Container providing methods for sending orientation events.

### Hora.orientation.change (implicit)

> Hora.orientation.change(title)  ⇒ null

Signifies that the orientation has been changed. 

**Note:** This is automatically set up by Hora.js when you run `Hora.init`.

```js
$(window).on('orientationchange', function() {
    Hora.orientation.change();
});
```

### Hora.action

Container providing methods for sending events that signify an action on a particular element. 

#### Migrating from Hora 1.1.0

In Hora v1.1.0, the Hora object had containers for many different elements. These containers each contained functions to send events for those elements.

For example, to send an event signifying that the breadcrumb had been clicked, you would use:

```js
Hora.breadcrumb.click();
```

Most of these containers have been removed from v2.0.0. You should now use Hora.action to send events for these objects.

If you want to send these events, they map from v1.1.0 to v2.0.0 as follows:

v1.1.0 | v2.0.0
-------|-------
Hora.search.toggle()            | Hora.action.toggle('Search')
Hora.newsletter.click()         | Hora.action.click('Newsletter')
Hora.pagination.click()         | Hora.action.click('Pagination')
Hora.footer.click()             | Hora.action.click('Footer')
Hora.breadcrumb.click()         | Hora.action.click('Breadcrumb')
Hora.backToTop.click()          | Hora.action.click('Back To Top')
Hora.sidebar.open(title)        | Hora.action.open('Sidebar - ' + title)
Hora.sidebar.close(title)       | Hora.action.close('Sidebar - ' + title)
Hora.sizeGuide.open(title)      | Hora.action.open('Size Guide - ' + title)
Hora.color.change(title)        | Hora.action.change('Color - ' + title)
Hora.emailFriend.open(title)    | Hora.action.open('Email Friend - ' + title)
Hora.emailBack.open(title)      | Hora.action.open('Email Me Back - ' + title)


The following are not supported by Hora.action; use Hora.send instead

v1.1.0 | v2.0.0
-------|-------
Hora.filter.change(title, type, amount)     | Hora.send('Filter - ' + title, 'Change: ' + type, amount)
Hora.filter.toggle(title)                   | Hora.action.toggle('Filter - ' + title)
Hora.navigation.click(menuTitle, itemTitle) | Hora.send('Navigation - ' + menuTitle, 'Click', itemTitle)
Hora.quantity.change(title, amount)         | Hora.send('Quantity - ' + title, 'Change', null, amount)
Hora.size.change(title, amount)             | Hora.send('Size - ' + title, 'Change', null, amount)
Hora.minicart.toggle()                      | Hora.action.toggle('Mini-Cart')
Hora.minicart.enableEdit()                  | Hora.send('Mini-Cart', 'Enable Edit')
Hora.minicart.disableEdit()                 | Hora.send('Mini-Cart', 'Disable Edit')
Hora.minicart.changeQuantity(amount)        | Hora.quantity.change('Mini-Cart', amount)
Hora.cart.addItem()                         | Hora.send('Cart', 'Add Item', 'None', 0)
Hora.cart.removeItem()                      | Hora.send('Cart', 'Remove Item', 'None', 0)
Hora.checkout.start(message)                | Hora.send('Checkout', 'Start', message)
Hora.review.read(title)                     | Hora.send('Review - ' + title, 'Read')

Still using Hora v1.1.0? [You can see the old API here.](https://github.com/mobify/hora.js/wiki/Home/beaccd754174b7bdaea27f1da19e45411d751138)


### Hora.action.click

> Hora.action.click(title)  ⇒ null

Signifies that an element, specified by `title`, has been clicked.

```js
$('.c-breadcrumbs').click(function() {
    Hora.action.click('Breadcrumb');
});
```

### Hora.action.toggle

> Hora.action.toggle(title)  ⇒ null

Signifies that an element, specified by `title`, has been toggled.

```js
$('.js-toggle-search').click(function() {
    Hora.action.toggle('Search');
});
```

### Hora.action.change

> Hora.action.change(title)  ⇒ null

Signifies that an element, specified by `title`, has been changed. If you need to send the changed value as well, use `Hora.send(title, 'Change', null, amount)`

```js
$('.js-color-changer').click(function() {
    Hora.action.change('Color - PDP');
});
```

### Hora.action.open

> Hora.action.open(title)  ⇒ null

Signifies that an element, specified by `title`, has been opened.

```js
var pikabu = new Pikabu({
    ...
    onOpened: function() {
        Hora.action.open('Sidebar - Primary');
    }
});
```

### Hora.action.close

> Hora.action.close(title)  ⇒ null

Signifies that an element, specified by `title`, has been closed.

```js
var pikabu = new Pikabu({
    ...
    onClosed: function() {
        Hora.action.close('Sidebar - Primary');
    }
});
```


### Hora.carousel

Container providing methods for sending carousel events.

### Hora.carousel.load

> Hora.carousel.load(title, totalSlides)  ⇒ null

Signifies that the carousel has been loaded. 

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = new window.Mobify.UI.Scooch($productGallery[0], {
    ...
});

Hora.carousel.load('PDP', $productGallery.find('.js-scooch-item').length);
```

### Hora.carousel.slide

> Hora.carousel.slide(title, currentSlide)  ⇒ null

Triggered when a carousel has moved to a new slide.

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = $productGallery.scooch({
    ...
});

$productGallery.on('afterSlide', function(e, oldIdx, newIdx) {
    Hora.carousel.slide('PDP', newIdx);
});
```

### Hora.carousel.zoom

> Hora.carousel.zoom(title, currentSlide)  ⇒ null

Triggered when a carousel item has been zoomed.

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = $productGallery.scooch{
    ...
});

$productGallery.find('.js-scooch-item a').each(function() {
    var magnifik = $(this).magnifik({
        ...
    });

    magnifik.$element.bind('magnifik:open', function() {
        var currentSlide = $productGallery.find('.js-scooch-item.scooch--active').index() + 1;

        Hora.carousel.zoom('PDP', currentSlide);
    });
});
```

### Hora.carousel.slideClick

> Hora.carousel.zoom(title, currentSlide)  ⇒ null

Triggered when a carousel item has been clicked.

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = $productGallery.scooch({
    ...
});

$productGallery.find('.js-scooch-item a').on('touchstart', function() {
    var currentSlide = $productGallery.find('.js-scooch-item.scooch--active').index() + 1;

    Hora.carousel.slideClick('PDP', currentSlide);
});
```

### Hora.carousel.iconClick

> Hora.carousel.iconClick(title, currentSlide, direction)  ⇒ null

Triggered when the icons are used to move between slides.

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = $productGallery.scooch({
    ...
});

$productGallery.find('a.js-prev, a.js-next').on('touchstart', function() {
    var currentSlide = $productGallery.find('.js-scooch-item.scooch--active').index() + 1;
    var direction = $(this).hasClass('js-next') ? 'next' : 'prev';

    Hora.carousel.iconClick('PDP', currentSlide, direction);
});
```

### Hora.accordion

Container providing methods for sending accordion events.

### Hora.accordion.load

> Hora.accordion.load(title, totalItems)  ⇒ null

Signifies that the accordion has been loaded. 

```js
var $productInfo = $('.js-productDetail__Info');

var productInfoScooch = $productInfo.bellows({
    ...
});

Hora.accordion.load('Product Info', $productInfo.find('.js-bellows-item').length);
```

### Hora.accordion.open

> Hora.accordion.open(title, totalItems)  ⇒ null

Signifies that the accordion has been opened. 

```js
var $productInfo = $('.js-productDetail__Info');

var productInfoScooch = $productInfo.bellows({
    'opened': function(e, ui) {
        Hora.accordion.open('Product Info', ui.item.index() + 1);
    }
});
```

### Hora.accordion.close

> Hora.accordion.close(title, totalItems)  ⇒ null

Signifies that the accordion has been closeed. 

```js
var $productInfo = $('.js-productDetail__Info');

var productInfoScooch = $productInfo.scooch({
    'closed': function(e, ui) {
        Hora.accordion.close('Product Info', ui.item.index() + 1);
    }
});
```

### Hora.error

Container providing methods for sending error events.

### Hora.error.generic

> Hora.error.generic(message = null)  ⇒ null

> message = Message text

Triggered when any generic error happens.

```js
Hora.error.generic(message);
```

### Hora.error.alert

> Hora.error.alert(message = null)  ⇒ null

> message = Unknown Error

Triggered when a alert happens.

```js
Hora.error.alert(message);
```

### Hora.scroll

Container providing methods for sending scroll events.

### Hora.scroll.up

> Hora.scroll.up(title = null)  ⇒ null

> title = PLP

Triggered when a scroll up happens.

```js
Hora.scroll.up('PLP');
```

### Hora.scroll.down

> Hora.scroll.down(title = null)  ⇒ null

> title = PLP

Triggered when a scroll down happens.

```js
Hora.scroll.down('PLP');
```

### Hora.scroll.top

> Hora.scroll.top(title = null)  ⇒ null

> title = PLP

Triggered when the scroll position hits the top of some element.

```js
Hora.scroll.top('PLP');
```

### Hora.scroll.bottom

> Hora.scroll.bottom(title = null)  ⇒ null

> title = PLP

Triggered when the scroll position hits the bottom of some element.

```js
Hora.scroll.bottom('PLP');
```
