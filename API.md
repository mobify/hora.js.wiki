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

Triggered when a carousel done a slide.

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

### Hora.carousel.arrowClick

> Hora.carousel.arrowClick(title, currentSlide, direction)  ⇒ null

Triggered when a carousel item has been clicked.

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = $productGallery.scooch({
    ...
});

$productGallery.find('a.js-prev, a.js-next').on('touchstart', function() {
    var currentSlide = $productGallery.find('.js-scooch-item.scooch--active').index() + 1;
    var direction = $(this).hasClass('js-next') ? 'next' : 'prev';

    Hora.carousel.arrowClick('PDP', currentSlide, direction);
});
```

### Hora.carousel.arrowClick

> Hora.carousel.arrowClick(title, currentSlide, direction)  ⇒ null

Triggered when a carousel item has been clicked.

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = $productGallery.scooch({
    ...
});

$productGallery.find('a.js-prev, a.js-next').on('touchstart', function() {
    var currentSlide = $productGallery.find('.js-scooch-item.scooch--active').index() + 1;
    var direction = $(this).hasClass('js-next') ? 'next' : 'prev';

    Hora.carousel.arrowClick('PDP', currentSlide, direction);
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

### Hora.cart

Container providing methods for sending cart events.

### Hora.cart.addItem

> Hora.cart.addItem(position = null)  ⇒ null

> position = Fixed Click from PDP, Fixed Click from PLP, Fixed Click from Cart, Static Click from PDP, Static Click from PLP, Static Click from Cart, Click from Mini-Cart

Triggered when a cart item has been added. 

**Note:** If there are carousels setup, and all slides have been viewed, this will send an "Cart > Add Item After View All Carousel Items" event. Otherwise it will send a "Cart > Add Item" event.

```js
Ply.core.listen('addToCart', function() {
    Hora.cart.addItem();
});
```

### Hora.cart.removeItem

> Hora.cart.removeItem(position = null)  ⇒ null

> position = Fixed Click from PDP, Fixed Click from PLP, Fixed Click from Cart, Static Click from PDP, Static Click from PLP, Static Click from Cart, Click from Mini-Cart

Triggered when a cart item has been removed. 

**Note:** If there are carousels setup, and all slides have been viewed, this will send an "Cart > Add Item After View All Carousel Items" event. Otherwise it will send a "Cart > Add Item" event.

```js
Ply.core.listen('removeFromCart', function() {
    Hora.cart.removeItem();
});
```

### Hora.minicart

Container providing methods for sending mini-cart events.

### Hora.minicart.toggle

> Hora.minicart.toggle()  ⇒ null

Triggered when the mini-cart has been toggled (shown/hidden).

```js
$('.js-mini-cart__toggle').click(function() {
    Hora.minicart.toggle();
});
```

Container providing methods for sending mini-cart events.

### Hora.minicart.enableEdit

> Hora.minicart.enableEdit()  ⇒ null

Triggered when the mini-cart editing has been enabled.

```js
Ply.core.listen('cartEditEnabled', function() {
    Hora.minicart.enableEdit();
});
```

### Hora.minicart.disableEdit

> Hora.minicart.disableEdit()  ⇒ null

Triggered when the mini-cart editing has been disabled.

```js
Ply.core.listen('cartEditDisabled', function() {
    Hora.minicart.enableEdit();
});
```

### Hora.minicart.changeQuantity

> Hora.minicart.changeQuantity()  ⇒ null

> type = Increase, Decrease

Triggered when the mini-cart item quantity has been changed.

```js
Ply.core.listen('quantityChanged', function() {
    var type = newQuantity > oldQuantity ? 'Increase' : 'Decrease';

    Hora.minicart.changeQuantity(type);
});
```

### Hora.search

Container providing methods for sending search events.

### Hora.search.toggle

Container providing methods for sending search events.

> Hora.search.toggle()  ⇒ null

Triggered when the search has been toggled (shown/hidden).

```js
$('.js-toggle-search').click(function() {
    Hora.search.toggle();
});
```

### Hora.newsletter

Container providing methods for sending newsletter events.

### Hora.newsletter.click

> Hora.newsletter.click()  ⇒ null

Triggered when the newsletter has been clicked with anywhere.

```js
$('.c-newsletter').click(function() {
    Hora.newsletter.click();
});
```

### Hora.pagination

Container providing methods for sending pagination events.

### Hora.pagination.click

> Hora.pagination.click()  ⇒ null

Triggered when the pagination has been clicked with anywhere.

```js
$('.c-pagination').click(function() {
    Hora.pagination.click();
});
```

### Hora.footer

Container providing methods for sending footer events.

### Hora.footer.click

> Hora.footer.click()  ⇒ null

Triggered when the footer has been clicked with anywhere.

```js
$('.c-social, .t-footer__links').click(function() {
    Hora.footer.click();
});
```

### Hora.breadcrumb

Container providing methods for sending breadcrumb events.

### Hora.breadcrumb.click

> Hora.breadcrumb.click()  ⇒ null

Triggered when the breadcrumb has been clicked with anywhere.

```js
$('.c-breadcrumbs').click(function() {
    Hora.breadcrumb.click();
});
```

### Hora.backToTop

Container providing methods for sending backToTop events.

### Hora.backToTop.click

> Hora.backToTop.click()  ⇒ null

Triggered when the backToTop has been clicked.

```js
$('.c-back-to-top a').click(function() {
    Utils.scroll(document.body, 'scrollTop', 0, 300);

    Hora.backToTop.click();

    return false;
});
```

### Hora.sidebar

Container providing methods for sending sidebar events.

### Hora.sidebar.open

> Hora.sidebar.open()  ⇒ null

Triggered when the sidebar has been clicked with anywhere.

```js
$('.c-sidebars').click(function() {
    Hora.sidebar.open();
});
```

### Hora.sidebar.close

> Hora.sidebar.close()  ⇒ null

Triggered when the sidebar has been clicked with anywhere.

```js
$('.c-sidebars').click(function() {
    Hora.sidebar.close();
});
```

### Hora.sideGuide

Container providing methods for sending side guide events.

### Hora.sideGuide.open

> Hora.sideGuide.open()  ⇒ null

Triggered when the side guide has been opened.

```js
$('.js-size-guide').on('click', function(e) {
    Hora.sizeGuide.open('PDP');
});
```

### Hora.filters

Container providing methods for sending filter events.

### Hora.filters.toggle

> Hora.filters.toggle()  ⇒ null

Triggered when the filters has been toggled.

```js
$('.js-filter-results-button').on('click', function() {
    Hora.filters.toggle('PLP');
});
```

### Hora.pagination

Container providing methods for sending pagination events.

### Hora.pagination.click

> Hora.pagination.click()  ⇒ null

Triggered when the pagination has been click.

```js
$('.c-pagination').click(function() {
    Hora.pagination.click();
});
```

### Hora.error

Container providing methods for sending error events.

### Hora.error.generic

> Hora.error.generic(message = null)  ⇒ null

> message = Message text

Triggered when any generic error happens.

```js
Hora.error.alert(message);
```

### Hora.error.console

> Hora.error.console(message = null)  ⇒ null

> message = Undefined x variable

Triggered when a console error happens.

```js
Hora.error.console(message);
```

### Hora.error.alert

> Hora.error.alert(message = null)  ⇒ null

> message = Unknown Error

Triggered when a alert happens.

```js
Hora.error.alert(message);
```

### Hora.error.unsuccessfulSubmission

> Hora.error.unsuccessfulSubmission(reason = null)  ⇒ null

> reason = Invalid Email Address

Triggered when an unsuccessfull submission happens.

```js
Hora.error.unsuccessfulSubmission(reason);
```

### Hora.error.unsuccessfulAddToCart

> Hora.error.unsuccessfulAddToCart(reason = null)  ⇒ null

> reason = Out of Stock

Triggered when an unsuccessfull add to cart happens.

```js
Hora.error.unsuccessfulAddToCart(reason);
```

### Hora.error.unsuccessfulPlaceOrder

> Hora.error.unsuccessfulPlaceOrder(reason = null)  ⇒ null

> reason = Invalid Email Address

Triggered when an unsuccessfull order happens.

```js
Hora.error.unsuccessfulPlaceOrder(reason);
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

### Hora.color

Container providing methods for sending color events.

### Hora.color.change

> Hora.color.change(title = null)  ⇒ null

> title = PLP

Triggered when a color change happens.

```js
Hora.color.change('PLP');
```

### Hora.quantity

Container providing methods for sending quantity events.

### Hora.quantity.change

> Hora.quantity.change(title = null)  ⇒ null

> title = PLP

Triggered when a quantity change happens.

```js
Hora.quantity.change('PLP');
```

### Hora.size

Container providing methods for sending size events.

### Hora.size.change

> Hora.size.change(title = null)  ⇒ null
> title = PLP

Triggered when a size change happens.

```js
Hora.size.change('PLP');
```

### Hora.navigation

Container providing methods for sending navigation events.

### Hora.navigation.click

> Hora.navigation.click(menuTitle, itemTitle)  ⇒ null

> menuTitle = Top Nav

> itemTitle = Womens

Triggered when a navigation click happens. 

```js
Hora.navigation.click('Top Nav', 'Womens');
```

### Hora.emailFriend

Container providing methods for sending email friend events.

### Hora.emailFriend.open

> Hora.emailFriend.open(title = null)  ⇒ null
> title = PLP

Triggered when the email friend model is opened.

```js
Hora.emailFriend.open('PLP');
```

### Hora.emailMeBack

Container providing methods for sending email me back events.

### Hora.emailMeBack.open

> Hora.emailMeBack.open(title = null)  ⇒ null

> title = PLP

Triggered when the email me back model is opened.

```js
Hora.emailMeBack.open('PLP');
```

### Hora.reviews

Container providing methods for sending reviews events.

### Hora.reviews.read

> Hora.reviews.read(title = null)  ⇒ null

> title = PLP

Triggered when the reviews have been read.

```js
Hora.reviews.read('PLP');
```

### Hora.transaction

Container providing methods for sending transaction events.

### Hora.transaction.send

> Hora.transaction.send(transactionId, affiliation, transaction, transactionItems)  ⇒ null

> **transactionId (string)** Transaction ID

> **affiliation (string)** Affiliation name (usually the store name)

> **transaction (object)** Transaction data (order totals)

> **transactionItems (array)** Transaction items, each an object containing the product data

```js
Hora.transaction.send('1234', 'Acme Clothing', {
    revenue: 11.99,
    shipping: 5,
    tax: 1.29,
    currency: 'USD'
}, []);
```

```js
Hora.transaction.send(
    '1234',
    'Acme Clothing',
    {
        revenue: 11.99,
        shipping: 5,
        tax: 1.29,
        currency: 'USD'
    },
    [
        {
            name: 'Fluffy Pink Bunnies',
            sku: 'DD23444',
            category: 'Party Toys',
            price: 11.99,
            quantity: 1
        },
        {
            name: 'Fluffy Ducks',
            sku: 'DD23445',
            category: 'Party Toys',
            price: 11.99,
            quantity: 1
        },
        {
            name: 'Fluffy Snails',
            sku: 'DD23446',
            category: 'Party Toys',
            price: 11.99,
            quantity: 1
        }
    ]); 
```