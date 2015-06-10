## 2.1. Basic Interactions

Example 1:

```js
$('.js-toggle-search').click(function() {
    Hora.action.toggle('Search');
});

$('.c-breadcrumbs').click(function() {
    Hora.action.click('Breadcrumb');
});

$('.c-back-to-top a').click(function() {
    Hora.action.click('Back To Top');
});

$('.c-newsletter').click(function() {
    Hora.actions.click('Newsletter');
});

$('.c-social, .t-footer__links').click(function() {
    Hora.action.click('Footer');
});

$('.c-pagination').click(function() {
    Hora.action.click('Pagination');
});

var pikabu = new Pikabu({
    ...
    onOpened: function() {
        Hora.action.open('Sidebar - Primary');
    },
    onClosed: function() {
        Hora.action.close('Sidebar - Primary');
    }
});
```

| [View Action API](https://github.com/mobify/hora.js/wiki/API#horaaction) |
|-----|


## 2.2. Tracking Carousel Interactions

Example 2:

```js
var $carousel = $('.m-scooch').scooch();

// send an event when the carousel loads and set up the carousel for tracking
Hora.carousel.load('PDP', $carousel.find('.m-item').length);

// send an event when the slide changes
$carousel.on('afterSlide', function(e, prevIndex, newIndex) {
    Hora.carousel.slide('PDP', newIndex);
});


```
| [View Carousel API](https://github.com/mobify/hora.js/wiki/API#horacarousel) |
|-----|


## 2.3. Tracking Accordion Interactions

Example 3:

```js
var $productInfo = $('.bellows');

$productInfo.bellows({
    opened: function(e, ui) {
        Hora.accordion.open('PDP', ui.item.index());

        if (ui.item.is('.js-reviews')) {
            Hora.reviews.read('PDP');
        }
    },
    closed: function(e, ui) {
        Hora.accordion.close('PDP', ui.item.index());
    }
});

Hora.accordion.load('PDP', $productInfo.find('.bellows__item').length);
```

## 2.4. Tracking Sidebar Interactions

Example 4:

```js
$('.js-site-categories .t-sidebar__category-title-wrapper').click(function() {
    var title = $(this).text().trim();

    Hora.send('Navigation - Primary Sidebar', 'Click', title);
});

$('.js-site-categories .t-sidebar__sub-category-title').click(function() {
    var parentTitle = $(this).parents('.t-sidebar__category').find('.t-sidebar__category-title-wrapper').text().trim();
    var title = $(this).text().trim();

    Hora.send('Navigation - Primary Sidebar', 'Click', parentTitle + ' > ' + title);
});

$('.js-site-categories .t-sidebar__sub-category-links a').click(function() {
    var parentParentTitle = $(this).parents('.t-sidebar__category').find('.t-sidebar__category-title-wrapper').text().trim();
    var parentTitle = $(this).parents('.t-sidebar__subcategory').find('.t-sidebar__sub-category-title').text().trim();
    var title = $(this).text().trim();

    Hora.send('Navigation - Primary Sidebar', 'Click', parentParentTitle + ' > ' + parentTitle + ' > ' + title);
});
```