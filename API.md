### Hora.init

Initializes Hora and and sets up implicitly tracked events (eg. `Hora.orientation.change()`, `Hora.scroll.bottom(document)`).

### Hora.send

> Hora.send(n1 ... nx)
Primary method for sending events through to Mobify Analytics.

```js
Hora.send('Carousel - ' + title, 'swipe', 'Slide #' + currentSlide);
Hora.send('Carousel - ' + title, 'load', totalSlides + '', NON_INTERACTION);
Hora.send('Orientation Change', data, NON_INTERACTION);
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





Hora.setup - Explicit - Initializes Hora and sets up implicitly tracked events: Hora.orientationChange, Hora.scrollToBottom.
Hora.proxyClassicAnalytics - Explicit - Will capture classic Google Analytics calls and record them as custom events in GA
Hora.orientationChange - Implicit - Tracks when the orientation has been changed
Hora.carouselSwipe - Explicit - [title, currentSlide] - Tracks carousel slides, the first time it's swiped, and when all slides have been viewed.
Hora.carouselLoad - Explicit - [title, totalSlides] - Tracks when the carousel is first setup and is required for other carousel events to work.
Hora.carouselZoom - Explicit - [title, currentSlide] - Tracks image zooms inside the carousel.
Hora.carouselSlideClick - Explicit - [title, currentSlide] - Tracks click events on the slide.
Hora.carouselArrowClick - Explicit - [title, currentSlide, direction] - Tracks left/right arrow clicks.
Hora.navigationClick - Explicit - [menuTitle, itemTitle] - Tracks navigations click events.
Hora.searchToggle - Explicit - Tracks toggling search.
Hora.minicartToggle - Explicit - Tracks toggling minicart.
Hora.breadcrumbClick - Explicit - Tracks breadcrumb click events.
Hora.backToTopClick - Explicit - Tracks back to top click events.
Hora.newsletterInteraction - Explicit - Tracks interactions with the newsletter area.
Hora.footerInteraction - Explicit - Tracks interactions with the footer area.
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
Hora.sidebarOpened - Explicit - [title] - Tracks when a sidebar has been opened.
Hora.sidebarClosed - Explicit - [title] - Tracks when a sidebar has been closed.
Hora.cartItemAdded - Explicit - Tracks when an item has been added to cart.
Hora.minicartRemoveItem - Explicit - Tracks when an item has been removed via the minicart.
Hora.minicartEditEnable - Explicit - Tracks when the minicart items are being edited.
Hora.minicartEditDisable - Explicit - Tracks when the minicart items have stopped being edited.
Hora.minicartChangeQuantity - Explicit - Tracks when the minicart item quantities have been changed.
Hora.accordionOpen - Explicit - [title, currentItem] - Tracks when an accordion item has been opened.
Hora.accordionClose - Explicit - [title, currentItem] - Tracks when an accordion item has been closed.
Hora.accordionLoad - Explicit - [title, totalItems] - Tracks when an accordion has been setup and is required for the other accordion events to work.