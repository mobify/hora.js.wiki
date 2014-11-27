### Hora.init

Initializes Hora and and sets up implicitly tracked events (eg. `Hora.orientation.change()`, `Hora.scroll.bottom(document)`).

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
    Wiretap.orientation.change();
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

Wiretap.carousel.load('PDP', $productGallery.find('.js-scooch-item').length);
```

### Hora.carousel.swipe

> Hora.carousel.swipe(title, currentSlide)  ⇒ null

Triggered when a carousel item has slid.

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = new window.Mobify.UI.Scooch($productGallery[0], {
    ...
});

$productGallery.on('afterSlide', function(e, oldIdx, newIdx) {
    Wiretap.carousel.swipe('PDP', newIdx);
});
```

### Hora.carousel.zoom

> Hora.carousel.zoom(title, currentSlide)  ⇒ null

Triggered when a carousel item has been zoomed.

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = new window.Mobify.UI.Scooch($productGallery[0], {
    ...
});

$productGallery.find('.js-scooch-item a').each(function() {
    var magnifik = new window.Mobify.UI.Magnifik(this, {
        ...
    });

    magnifik.$element.bind('magnifik:open', function() {
        var currentSlide = $productGallery.find('.js-scooch-item.scooch--active').index() + 1;

        Wiretap.carousel.zoom('PDP', currentSlide);
    });
});
```

### Hora.carousel.slideClick

> Hora.carousel.zoom(title, currentSlide)  ⇒ null

Triggered when a carousel item has been clicked.

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = new window.Mobify.UI.Scooch($productGallery[0], {
    ...
});

$productGallery.find('.js-scooch-item a').on('touchstart', function() {
    var currentSlide = $productGallery.find('.js-scooch-item.scooch--active').index() + 1;

    Wiretap.carousel.slideClick('PDP', currentSlide);
});
```

### Hora.carousel.arrowClick

> Hora.carousel.arrowClick(title, currentSlide, direction)  ⇒ null

Triggered when a carousel item has been clicked.

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = new window.Mobify.UI.Scooch($productGallery[0], {
    ...
});

$productGallery.find('a.js-prev, a.js-next').on('touchstart', function() {
    var currentSlide = $productGallery.find('.js-scooch-item.scooch--active').index() + 1;
    var direction = $(this).hasClass('js-next') ? 'next' : 'prev';

    Wiretap.carousel.arrowClick('PDP', currentSlide, direction);
});
```

### Hora.carousel.arrowClick

> Hora.carousel.arrowClick(title, currentSlide, direction)  ⇒ null

Triggered when a carousel item has been clicked.

```js
var $productGallery = $('.js-productDetail__gallery');

var productGalleryScooch = new window.Mobify.UI.Scooch($productGallery[0], {
    ...
});

$productGallery.find('a.js-prev, a.js-next').on('touchstart', function() {
    var currentSlide = $productGallery.find('.js-scooch-item.scooch--active').index() + 1;
    var direction = $(this).hasClass('js-next') ? 'next' : 'prev';

    Wiretap.carousel.arrowClick('PDP', currentSlide, direction);
});
```

### Hora.accordion

Container providing methods for sending accordion events.

### Hora.accordion.load

> Hora.accordion.load(title, totalItems)  ⇒ null

Signifies that the accordion has been loaded. 

```js
var $productInfo = $('.js-productDetail__Info');

var productInfoScooch = new window.Mobify.UI.Bellows($productInfo[0], {
    ...
});

Wiretap.accordion.load('Product Info', $productInfo.find('.js-bellows-item').length);
```

### Hora.accordion.open

> Hora.accordion.open(title, totalItems)  ⇒ null

Signifies that the accordion has been opened. 

```js
var $productInfo = $('.js-productDetail__Info');

var productInfoScooch = new window.Mobify.UI.Bellows($productInfo[0], {
    'opened': function(e, ui) {
        Wiretap.accordion.open('Product Info', ui.item.index() + 1);
    }
});
```

### Hora.accordion.close

> Hora.accordion.close(title, totalItems)  ⇒ null

Signifies that the accordion has been closeed. 

```js
var $productInfo = $('.js-productDetail__Info');

var productInfoScooch = new window.Mobify.UI.Bellows($productInfo[0], {
    'closed': function(e, ui) {
        Wiretap.accordion.close('Product Info', ui.item.index() + 1);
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
    Wiretap.cart.addItem();
});
```

### Hora.cart.removeItem

> Hora.cart.removeItem(position = null)  ⇒ null
> position = Fixed Click from PDP, Fixed Click from PLP, Fixed Click from Cart, Static Click from PDP, Static Click from PLP, Static Click from Cart, Click from Mini-Cart

Triggered when a cart item has been removed. 

**Note:** If there are carousels setup, and all slides have been viewed, this will send an "Cart > Add Item After View All Carousel Items" event. Otherwise it will send a "Cart > Add Item" event.

```js
Ply.core.listen('removeFromCart', function() {
    Wiretap.cart.removeItem();
});
```

### Hora.minicart

Container providing methods for sending mini-cart events.

### Hora.minicart.toggle

> Hora.minicart.toggle()  ⇒ null

Triggered when the mini-cart has been toggled (shown/hidden).

```js
$('.js-mini-cart__toggle').click(function() {
    Wiretap.minicart.toggle();
});
```

Container providing methods for sending mini-cart events.

### Hora.minicart.enableEdit

> Hora.minicart.enableEdit()  ⇒ null

Triggered when the mini-cart editing has been enabled.

```js
Ply.core.listen('cartEditEnabled', function() {
    Wiretap.minicart.enableEdit();
});
```

### Hora.minicart.disableEdit

> Hora.minicart.disableEdit()  ⇒ null

Triggered when the mini-cart editing has been disabled.

```js
Ply.core.listen('cartEditDisabled', function() {
    Wiretap.minicart.enableEdit();
});
```

### Hora.minicart.changeQuantity

> Hora.minicart.changeQuantity()  ⇒ null
> type = Increase, Decrease

Triggered when the mini-cart item quantity has been changed.

```js
Ply.core.listen('quantityChanged', function() {
    var type = newQuantity > oldQuantity ? 'Increase' : 'Decrease';

    Wiretap.minicart.changeQuantity(type);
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
    Wiretap.search.toggle();
});
```

### Hora.newsletter

Container providing methods for sending newsletter events.

### Hora.newsletter.interact

> Hora.newsletter.interact()  ⇒ null

Triggered when the newsletter has been interacted with anywhere.

```js
$('.c-newsletter').click(function() {
    Wiretap.newsletter.interact();
});
```

### Hora.pagination

Container providing methods for sending pagination events.

### Hora.pagination.interact

> Hora.pagination.interact()  ⇒ null

Triggered when the pagination has been interacted with anywhere.

```js
$('.c-pagination').click(function() {
    Wiretap.pagination.interact();
});
```

### Hora.footer

Container providing methods for sending footer events.

### Hora.footer.interact

> Hora.footer.interact()  ⇒ null

Triggered when the footer has been interacted with anywhere.

```js
$('.c-social, .t-footer__links').click(function() {
    Wiretap.footer.interact();
});
```

### Hora.breadcrumb

Container providing methods for sending breadcrumb events.

### Hora.breadcrumb.interact

> Hora.breadcrumb.interact()  ⇒ null

Triggered when the breadcrumb has been interacted with anywhere.

```js
$('.c-breadcrumbs').click(function() {
    Wiretap.breadcrumb.interact();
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

    Wiretap.backToTop.click();

    return false;
});
```

### Hora.sidebar

Container providing methods for sending sidebar events.

### Hora.sidebar.open

> Hora.sidebar.open()  ⇒ null

Triggered when the sidebar has been interacted with anywhere.

```js
$('.c-sidebars').click(function() {
    Wiretap.sidebar.open();
});
```

### Hora.sidebar.close

> Hora.sidebar.close()  ⇒ null

Triggered when the sidebar has been interacted with anywhere.

```js
$('.c-sidebars').click(function() {
    Wiretap.sidebar.close();
});
```

Hora.navigationClick - Explicit - [menuTitle, itemTitle] - Tracks navigations click events.

Hora.paginationInteraction - Explicit - Tracks interactions with the pagination area.
Hora.filtersToggle - Explicit - Tracks toggling product filters.
Hora.scrollToBottom - Implicit - Tracks when the user has scrolled to the bottom of the page. 
Hora.sizeGuideOpen - Explicit - Tracks when the size guide is opened.
Hora.emailFriend - Explicit - Tracks when the email a friend modal is opened.
Hora.emailMeBack - Explicit - Tracks when the email me back modal is opened.
Hora.adjustColor - Explicit - [title] - Tracks when the product color has been adjusted.
Hora.adjustQuantity - Explicit - [title, amount] - Tracks when the product quantity has been adjusted.
Hora.adjustSize - Explicit - [title, amount] - Tracks when the product size has been adjusted.
Hora.error - Explicit - [title, comment] - Records any errors that have occurred.
Hora.checkReviews - Explicit - [title] - Tracks when the user checks the product reviews.
Hora.cartItemAdded - Explicit - Tracks when an item has been added to cart.
Hora.accordionOpen - Explicit - [title, currentItem] - Tracks when an accordion item has been opened.
Hora.accordionClose - Explicit - [title, currentItem] - Tracks when an accordion item has been closed.
Hora.accordionLoad - Explicit - [title, totalItems] - Tracks when an accordion has been setup and is required for the other accordion events to work.