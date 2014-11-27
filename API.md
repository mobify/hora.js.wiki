### Hora.init

Initializes Hora and and sets up implicitly tracked events (eg. `Hora.orientation.change()`, `Hora.scroll.bottom(document)`).

### Hora.send

Primary method for sending events through to Mobify Analytics.

### Hora.carousel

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





Vivamus feugiat molestie libero quis condimentum. Donec ut nisl quam. Aenean nec augue eu sapien tincidunt iaculis a ac mauris. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Fusce varius, mauris ac accumsan bibendum, nisl nisl tincidunt tellus, nec viverra justo nulla quis tellus. Suspendisse dapibus interdum eros, et fringilla risus imperdiet et.

Vivamus feugiat molestie libero quis condimentum. Donec ut nisl quam. Aenean nec augue eu sapien tincidunt iaculis a ac mauris. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Fusce varius, mauris ac accumsan bibendum, nisl nisl tincidunt tellus, nec viverra justo nulla quis tellus. Suspendisse dapibus interdum eros, et fringilla risus imperdiet et.

Vivamus feugiat molestie libero quis condimentum. Donec ut nisl quam. Aenean nec augue eu sapien tincidunt iaculis a ac mauris. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Fusce varius, mauris ac accumsan bibendum, nisl nisl tincidunt tellus, nec viverra justo nulla quis tellus. Suspendisse dapibus interdum eros, et fringilla risus imperdiet et.

Vivamus feugiat molestie libero quis condimentum. Donec ut nisl quam. Aenean nec augue eu sapien tincidunt iaculis a ac mauris. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Fusce varius, mauris ac accumsan bibendum, nisl nisl tincidunt tellus, nec viverra justo nulla quis tellus. Suspendisse dapibus interdum eros, et fringilla risus imperdiet et.

Vivamus feugiat molestie libero quis condimentum. Donec ut nisl quam. Aenean nec augue eu sapien tincidunt iaculis a ac mauris. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Fusce varius, mauris ac accumsan bibendum, nisl nisl tincidunt tellus, nec viverra justo nulla quis tellus. Suspendisse dapibus interdum eros, et fringilla risus imperdiet et.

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