## 2.1. Basic Interactions

Example 1:

```js
$('.js-toggle-search').click(function() {
    Hora.search.toggle();
});

$('.js-mini-cart__toggle').click(function() {
    Hora.minicart.toggle();
});

$('.c-breadcrumbs').click(function() {
    Hora.breadcrumb.click();
});

$('.c-back-to-top a').click(function() {
    Hora.backToTop.click();
});

$('.c-newsletter').click(function() {
    Hora.newsletter.interact();
});

$('.c-social, .t-footer__links').click(function() {
    Hora.footer.interact();
});

$('.c-pagination').click(function() {
    Hora.pagination.interact();
});
```

| [View Source](../blob/master/examples/basic-interactions.js) |
|-----|

## 2.2. Tracking Sidebar Open/Close

Example 2:

```js
var pikabu = new Pikabu({
    ...
    onOpened: function() {
        Hora.sidebar.open('Primary');
    },
    onClosed: function() {
        Hora.sidebar.close('Primary');
    }
});
```

## 2.3. Tracking Carousel Interactions

Example 3:

TODO

## 2.4. Tracking Accordion Interactions

Example 4:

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

    Hora.navigation.click('Primary Sidebar', title);
});

$('.js-site-categories .t-sidebar__sub-category-title').click(function() {
    var parentTitle = $(this).parents('.t-sidebar__category').find('.t-sidebar__category-title-wrapper').text().trim();
    var title = $(this).text().trim();

    Hora.navigation.click('Primary Sidebar', parentTitle + ' > ' + title);
});

$('.js-site-categories .t-sidebar__sub-category-links a').click(function() {
    var parentParentTitle = $(this).parents('.t-sidebar__category').find('.t-sidebar__category-title-wrapper').text().trim();
    var parentTitle = $(this).parents('.t-sidebar__subcategory').find('.t-sidebar__sub-category-title').text().trim();
    var title = $(this).text().trim();

    Hora.navigation.click('Primary Sidebar', parentParentTitle + ' > ' + parentTitle + ' > ' + title);
});
```