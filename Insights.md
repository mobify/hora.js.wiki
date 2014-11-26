


## Questions

<table>
    <thead>
        <tr>
            <th>
                <div>
                    Event Category
                </div>
            </th>

            <th>
                <div>
                    Event Action
                </div>
            </th>

            <th>
                <div>
                    Event Label
                </div>
            </th>

            <th>
                <div>
                    Interaction
                </div>
            </th>

            <th>
                <div>
                    Code Example
                </div>
            </th>

            <th>
                <div>
                    Comments
                </div>
            </th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Orientation</td>

            <td><span style="color: rgb(0,51,102);">Change</span></td>

            <td><span style="color: rgb(0,51,102);">Landscape to Portrait,
            Portrait to Landscape</span></td>

            <td>N</td>

            <td>
                <p>Hora.orientation.change('Landscape to Portrait');</p>
            </td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>
                <p>Carousel - X</p>

                <p>X = Home, PDP, Related</p>
            </td>

            <td>First Swipe, First Click, First Icon, First Zoom, Slide,
            Click, Icon, Zoom</td>

            <td>Slide #1 to Slide #n</td>

            <td>Y</td>

            <td>
                <p><span>Hora</span>.carousel.swipe('Home',&nbsp;'Slide
                #1');<br>
                <span><span>Hora</span>.carousel.zoom('PDP',&nbsp;'Slide
                #2');</span>&nbsp;</p>
            </td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>
                <p>&nbsp;</p>
            </td>

            <td>Load, View All Items</td>

            <td>1 Total</td>

            <td>N, Y</td>

            <td><span>Hora</span>.carousel.load('Home',&nbsp;'5
            Total');<br>
            <span>Hora</span>.carousel.viewAllItems('PDP',&nbsp;'5
            Total');&nbsp;</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Color</td>

            <td><span>Change</span></td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.color.change('PDP');</td>

            <td><span>Not Implemented</span></td>
        </tr>

        <tr>
            <td>Quantity</td>

            <td><span>Change</span><span>&nbsp;</span></td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.quantity.change('PDP');&nbsp;</td>

            <td><span>Not Implemented</span></td>
        </tr>

        <tr>
            <td>Size</td>

            <td><span>Change</span><span>&nbsp;</span></td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.size.change('PDP');&nbsp;&nbsp;</td>

            <td><span>Not Implemented</span></td>
        </tr>

        <tr>
            <td>Scroll</td>

            <td>Down, Up, Bottom</td>

            <td>(content title)</td>

            <td>Y</td>

            <td><span>Hora</span>.scroll.down();<br>
            <span>Hora</span>.scroll.up();<br>
            <span>Hora</span>.scroll.bottom('PLP Product Grid');&nbsp;<br>
            <span>Hora</span>.scroll.bottom('Page');&nbsp;</td>

            <td>Not Implemented</td>
        </tr>

        <tr>
            <td>Error</td>

            <td>Unsuccessful Add to Cart, Unsuccessful Place Order*,
            Javascript Error*, Alert</td>

            <td>(error message)</td>

            <td>N</td>

            <td>
                <pre>
<span style=
"color: rgb(0,0,0);"><span>Hora</span>.error.unsuccessfulAddToCart</span><span style="color: rgb(102,102,0);">(</span><span style="color: rgb(0,136,0);">'Out of Stock'</span><span style="color: rgb(102,102,0);">);</span>
</pre>
                <pre>
<span style=
"color: rgb(0,0,0);"><span>Hora</span>.error.unsuccessfulPlaceOrder</span><span style="color: rgb(102,102,0);">(</span><span style="color: rgb(0,136,0);">'Invalid Email Address'</span><span style="color: rgb(102,102,0);">);<br></span>
</pre>
                <pre>
<span style=
"color: rgb(0,0,0);"><span>Hora</span>.error.console</span><span style=
"color: rgb(102,102,0);">(</span><span style=
"color: rgb(0,136,0);">'Undefined x variable'</span><span style=
"color: rgb(102,102,0);">);</span>
</pre>
                <pre>
<span style=
"color: rgb(0,0,0);"><span>Hora</span>.error.alert</span><span style=
"color: rgb(102,102,0);">(</span><span style=
"color: rgb(102,102,0);">);<br></span>
</pre>
            </td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td>Page Not Found*</td>

            <td>(url)</td>

            <td>&nbsp;</td>

            <td><span>Hora</span>.error.pageNotFound<span style=
            "color: rgb(102,102,0);">(</span><span style=
            "color: rgb(102,102,0);"><span style=
            "color: rgb(0,136,0);">window.location.href</span></span><span style="color: rgb(102,102,0);">);</span></td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>
                <p>X Sidebar</p>

                <p>X = Primary, Secondary&nbsp;</p>
            </td>

            <td>Open, Close</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>
                <pre>
<span style=
"color: rgb(0,0,0);"><span>Hora</span>.sidebar.open</span><span style=
"color: rgb(102,102,0);">(</span><span style=
"color: rgb(0,136,0);">'Primary'</span><span style=
"color: rgb(102,102,0);">);</span>
</pre>
                <pre>
<span style=
"color: rgb(0,0,0);"><span>Hora</span>.sidebar.close</span><span style=
"color: rgb(102,102,0);">(</span><span style=
"color: rgb(0,136,0);">'Primary'</span><span style=
"color: rgb(102,102,0);">);</span>
</pre>
            </td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>
                <p>Cart</p>
            </td>

            <td>Remove Item</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span style=
            "color: rgb(0,0,0);"><span>Hora</span>.cart.addItem</span><span style="color: rgb(102,102,0);"><span>(<span style="color: rgb(0,136,0);">'Product
            title'</span></span></span><span style=
            "color: rgb(102,102,0);">);<br>
            <span style=
            "color: rgb(0,0,0);"><span>Hora</span>.cart.removeItem</span><span>(<span style="color: rgb(0,136,0);">'Product
            title'</span></span><span>);<br>
            <span style=
            "color: rgb(0,0,0);"><span>Hora</span>.cart.addItemAfterViewAllCarouselItems</span><span>(<span style="color: rgb(0,136,0);">'Product
            title'</span></span><span>);</span>&nbsp;</span></span></td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td>Add Item, Add Item After View All Carousel Items</td>

            <td>Fixed Click from PDP, Fixed Click from PLP, Fixed Click
            from Cart, Static Click from PDP, Static Click from PLP, Static
            Click from Cart, Click from Mini-Cart</td>

            <td>Y</td>

            <td>&nbsp;</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>
                <p>Mini-Cart</p>
            </td>

            <td>Toggle, Enable Edit, Disable Edit</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span style=
            "color: rgb(0,0,0);"><span>Hora</span>.minicart.toggle</span><span style="color: rgb(102,102,0);">(</span><span style="color: rgb(102,102,0);">);<br>

            <span style=
            "color: rgb(0,0,0);"><span>Hora</span>.minicart.enableEdit</span><span>(</span><span>);<br>

            <span style=
            "color: rgb(0,0,0);"><span>Hora</span>.minicart.disableEdit</span><span>(</span><span>);</span></span></span></td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td>Adjust Quantity*</td>

            <td>Increase, Decrease</td>

            <td>Y</td>

            <td>
                <p><span style=
                "color: rgb(0,0,0);"><span>Hora</span>.minicart.changeQuantity</span><span style="color: rgb(102,102,0);">('Increase'</span><span style="color: rgb(102,102,0);">);
                -&gt; <span>Hora</span>.quantity.change('Mini-Cart',
                'Increase');</span></p>
            </td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>
                <p>Product Filters*</p>
            </td>

            <td>Toggle</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.filters.toggle('PLP');&nbsp;</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td>
                <p>Change: X (X = Size, Color, Brand, etc)</p>
            </td>

            <td>(amount)</td>

            <td>Y</td>

            <td><span>Hora</span>.filters.change('PLP', 'Size', '7');</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Search</td>

            <td>Toggle</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.search.toggle();</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Back to Top</td>

            <td>Click</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.backToTop.click();</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Breadcrumb</td>

            <td>Interact</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.breadcrumb.interact();</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Newsletter</td>

            <td>Interact</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.newsletter.interact();</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Footer</td>

            <td>Interact</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.footer.interact();</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Pagination</td>

            <td>Interact</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.pagination.interact();</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Size Guide</td>

            <td>Open</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.sizeGuide.open();</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Email a Friend</td>

            <td>Open</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.emailFriend.open();</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Email Me Back</td>

            <td>Open</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span>Hora</span>.emailMeBack.open();</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Navigation*</td>

            <td>Click Hero, Click Top Nav, Click Hamburger, Click Bottom
            Nav, Click Flyout, Click Pushdown, Click Popover, Click
            Breadcrumbs, Click Bellows, Click Back to Top, etc.</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>
                <p><span>Hora</span>.navigation.clickTopNav('Pants');</p>

                <p><span>Hora</span>.navigation.clickHamburger('Contact
                Us');</p>
            </td>

            <td>Not implemented</td>
        </tr>

        <tr>
            <td>
                <p>Product View</p>
            </td>

            <td>Change</td>

            <td>List View to Grid View, Grid View to List View</td>

            <td>N</td>

            <td>
                <p><span>Hora</span>.productView.change('PLP List');</p>

                <p><span>Hora</span>.productView.change('PLP Grid');</p>
            </td>

            <td>Not implemented</td>
        </tr>

        <tr>
            <td>Reviews*</td>

            <td>Scroll to Reviews, Read Review, Click Review</td>

            <td>10 Seconds, 30 Seconds, 60 Seconds, More Than 60
            Seconds</td>

            <td>N</td>

            <td>
                <p><span>Hora</span>.reviews.scroll();</p>

                <p><span>Hora</span>.reviews.read('60 seconds');<br>
                <span>Hora</span>.reviews.click();&nbsp;</p>
            </td>

            <td>Not implemented</td>
        </tr>

        <tr>
            <td>Checkout*</td>

            <td>Start</td>

            <td>Click from Cart, Click from Mini-Cart</td>

            <td>Y</td>

            <td>
                <pre>
&nbsp;<span>Hora</span>.checkout.start('<span>Click from Cart'</span>);
</pre>
                <pre>
<span>Hora</span>.checkout.start('<span>Click from Mini-Cart'</span>);
</pre>
            </td>

            <td>Not Implemented</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td>Fill In Address</td>

            <td>Line 1, Line 2, Line 3</td>

            <td>Y</td>

            <td>
                <pre>
<span style=
"color: rgb(0,0,0);"><span>Hora</span>.checkout.fillInAddress</span><span style="color: rgb(102,102,0);">(</span><span style="color: rgb(0,136,0);">'Line 2</span><span style="color: rgb(0,136,0);">'</span><span style="color: rgb(102,102,0);">);</span>
</pre>
            </td>

            <td>Not Implemented</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td><span>Same Billing and Shipping Address, Click CC
            Autoselector</span></td>

            <td><span>Yes, No</span></td>

            <td>Y</td>

            <td>
                <pre>
<span><span style=
"color: rgb(0,0,0);"><span>Hora</span>.checkout.sameBillingAndShipping(</span><span><span style="color: rgb(0,136,0);">true</span></span></span><span style="color: rgb(102,102,0);">);</span>
</pre>
            </td>

            <td>&nbsp;</td>
        </tr>
    </tbody>
</table>

To get the HTML for this table from Confluence, inspect the table in Chrome and select the TABLE element and run this code:
```
$($0).find('*').removeAttr('class').removeAttr('data-column').removeAttr('colspan')
```
Then beautify the resulting HTML and paste into here.