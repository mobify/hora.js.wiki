## 2.1. Basic Interactions

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam ac leo mollis, lacinia ex in, maximus mi. Integer pellentesque magna in nibh malesuada, eu porta nisi porta. Nullam id cursus lorem. Proin fringilla tempus finibus. Cras ac pulvinar nisi. Morbi viverra orci odio, at dictum nisi ullamcorper non. Curabitur in dictum dui. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Aliquam ultricies eros quis faucibus egestas. Pellentesque tempor sagittis risus et commodo. Donec nunc tellus, sodales venenatis cursus non, convallis vitae eros. Pellentesque ac orci dui. Nam nec pellentesque urna, et elementum est. Nullam feugiat volutpat est. Proin ut leo enim. Sed molestie augue vitae eleifend gravida.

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

Vivamus feugiat molestie libero quis condimentum. Donec ut nisl quam. Aenean nec augue eu sapien tincidunt iaculis a ac mauris. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Fusce varius, mauris ac accumsan bibendum, nisl nisl tincidunt tellus, nec viverra justo nulla quis tellus. Suspendisse dapibus interdum eros, et fringilla risus imperdiet et. Praesent lobortis orci orci, eget condimentum purus fermentum non. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.

## 2.2. Tracking carousel interactions

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam ac leo mollis, lacinia ex in, maximus mi. Integer pellentesque magna in nibh malesuada, eu porta nisi porta. Nullam id cursus lorem. Proin fringilla tempus finibus. Cras ac pulvinar nisi. Morbi viverra orci odio, at dictum nisi ullamcorper non. Curabitur in dictum dui. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Aliquam ultricies eros quis faucibus egestas. Pellentesque tempor sagittis risus et commodo. Donec nunc tellus, sodales venenatis cursus non, convallis vitae eros. Pellentesque ac orci dui. Nam nec pellentesque urna, et elementum est. Nullam feugiat volutpat est. Proin ut leo enim. Sed molestie augue vitae eleifend gravida.

Vivamus feugiat molestie libero quis condimentum. Donec ut nisl quam. Aenean nec augue eu sapien tincidunt iaculis a ac mauris. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Fusce varius, mauris ac accumsan bibendum, nisl nisl tincidunt tellus, nec viverra justo nulla quis tellus. Suspendisse dapibus interdum eros, et fringilla risus imperdiet et. Praesent lobortis orci orci, eget condimentum purus fermentum non. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.

## 2.3. Tracking accordion interactions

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
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam ac leo mollis, lacinia ex in, maximus mi. Integer pellentesque magna in nibh malesuada, eu porta nisi porta. Nullam id cursus lorem. Proin fringilla tempus finibus. Cras ac pulvinar nisi. Morbi viverra orci odio, at dictum nisi ullamcorper non. Curabitur in dictum dui. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Aliquam ultricies eros quis faucibus egestas. Pellentesque tempor sagittis risus et commodo. Donec nunc tellus, sodales venenatis cursus non, convallis vitae eros. Pellentesque ac orci dui. Nam nec pellentesque urna, et elementum est. Nullam feugiat volutpat est. Proin ut leo enim. Sed molestie augue vitae eleifend gravida.

Vivamus feugiat molestie libero quis condimentum. Donec ut nisl quam. Aenean nec augue eu sapien tincidunt iaculis a ac mauris. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Fusce varius, mauris ac accumsan bibendum, nisl nisl tincidunt tellus, nec viverra justo nulla quis tellus. Suspendisse dapibus interdum eros, et fringilla risus imperdiet et. Praesent lobortis orci orci, eget condimentum purus fermentum non. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.