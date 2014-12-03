## Getting Started

When you've installed Hora.js and start trigger events, the data is sent to Google Analytics. If you have a high traffic website, you should be able to see the events coming in immediately under the **Real-Time -> Events** area.

## Download

In order to get started analyzing the data, click this link to import the up-to-date dashboard and segments into your Google Analytics project: [https://www.google.com/analytics/web/template?uid=Ah537vCBSW6tNLDi_yAy6A](https://www.google.com/analytics/web/template?uid=Ah537vCBSW6tNLDi_yAy6A)

## Dashboard

In Google Analytics, Open **Dashboards -> Private -> Insights**. Here you will see the custom dashboard we've come up (and more may be coming). You can now the desired segments to the view, listed under 'Insights'. Let's try one!

Choose these two segments: "Insights - Checkout - With Secondary Information" and "Insights - Checkout - Without Secondary Information". Choose the date range, for example Nov 20, 2014 - Nov 25, 2014.

It should look similar to this: ![dashboard](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/icz1-f_r.png)

**Ecommerce Conversion Rate:** Use this to compare conversions.

**Sessions:** Use this to determine popularity.

**Revenue:** Compare this to sessions to determine if one of the segments has higher revenue pull.

**Sessions by Browser:** Use this to determine if the results are due to a better user experience on a particular browser or device.

## Current Segments

In Google Analytics, you can apply one or more of these segments to compare data in any of the audience views. We suggest **Audience -> Overview**.

* Insights - PDP
* Insights - PDP - Carousel Interaction
* Insights - PLP - Filters Interaction
* Insights - PDP - Add to Cart
* Insights - Open Share
* Insights - Open Share - Before Add to Cart
* Insights - Open Share - After Add to Cart
* Insights - Global - Sidebar - Opened
* Insights - PDP - Read Reviews
* Insights - PDP - Secondary Information
* Insights - Checkout - With Secondary Information
* Insights - Checkout - Without Secondary Information
* Insights - Checkout - With Touch Interactions
* Insights - Checkout - Without Touch Interactions
* Insights - Desktop Served As Tablet
* Insights - Mobile Served As Tablet


## Current Events

Events will come into Google Analytics in the following format: **Category > Action > Label > Value**

ie. If the first swipe on a PDP carousel is on slide #4, it will show up as: **Carousel - PDP > First Swipe Slide #4**

eg. Cart > Add item

eg. Checkout > Navigate

eg. Filters - PLP > Change: Size

eg. Orientation > Change Landscape to Portrait 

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
                    Comments
                </div>
            </th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Orientation</td>

            <td><span style="color: rgb(0,51,102);">Change Landscape to Portrait, Change Portrait to Landscape</span></td>

            <td></td>

            <td>N</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>
                <p>Carousel - X</p>

                <p>X = Home, PDP, Related</p>
            </td>

            <td>First Swipe Slide #n, First Click Slide #n, First Icon Slide #n, First Zoom Slide #n, Move Slide #n ,
            Click Slide #n, Icon Slide #n, Zoom Slide #n</td>

            <td></td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>
                <p>&nbsp;</p>
            </td>

            <td>Load, View All Items</td>

            <td></td>

            <td>N, Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Color</td>

            <td><span>Change</span></td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span></span></td>
        </tr>

        <tr>
            <td>Quantity</td>

            <td><span>Change</span><span>&nbsp;</span></td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span></span></td>
        </tr>

        <tr>
            <td>Size</td>

            <td><span>Change</span><span>&nbsp;</span></td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td><span></span></td>
        </tr>

        <tr>
            <td>Scroll</td>

            <td>Up: (content title), Down: (content title), Top: (content title), Bottom: (content title)</td>

            <td></td>

            <td>Y</td>

            <td></td>
        </tr>

        <tr>
            <td>Error</td>

            <td>Generic: (error message), Console: (error message), Alert: (error message), Unsuccessful Submission: (error message), Unsuccessful Add to Cart: (error message), Unsuccessful Place Order: (error message)</td>

            <td></td>

            <td>N</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td>Page Not Found: (url)</td>

            <td></td>

            <td>&nbsp;</td>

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

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>
                <p>Cart</p>
            </td>

            <td>Remove Item</td>

            <td>&nbsp;</td>

            <td>Y</td>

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
        </tr>

        <tr>
            <td>
                <p>Mini-Cart</p>
            </td>

            <td>Toggle, Enable Edit, Disable Edit</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td>Increase Quantity, Decrease Quantity</td>

            <td></td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>
                <p>Filters - X</p>
                <p>X = PLP, etc.</p>
            </td>

            <td>Toggle</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td>
                <p>Change: X (X = Size, Color, Brand, etc) - (amount)</p>
            </td>

            <td></td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Search</td>

            <td>Toggle</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Back to Top</td>

            <td>Click</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Breadcrumb</td>

            <td>Click</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Newsletter</td>

            <td>Click</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Footer</td>

            <td>Click</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Pagination</td>

            <td>Click</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Size Guide</td>

            <td>Open</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Email a Friend</td>

            <td>Open</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Email Me Back</td>

            <td>Open</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>Navigation*</td>

            <td>Click Hero, Click Top Nav, Click Hamburger, Click Bottom
            Nav, Click Flyout, Click Pushdown, Click Popover, Click
            Breadcrumbs, Click Bellows, Click Back to Top, etc.</td>

            <td>&nbsp;</td>

            <td>Y</td>

            <td>Not implemented</td>
        </tr>

        <tr>
            <td>
                <p>Product View</p>
            </td>

            <td>Change List View to Grid View, Change Grid View to List View</td>

            <td></td>

            <td>N</td>

            <td>Not implemented</td>
        </tr>

        <tr>
            <td>Reviews*</td>

            <td>Scroll to Reviews in X Seconds, Read Review in X Seconds, Click Review in X Seconds</td>

            <td></td>

            <td>N</td>

            <td>Not implemented</td>
        </tr>

        <tr>
            <td>Checkout</td>

            <td>Start From Click On PDP, Start From Click On Cart, Start From Click On Mini-Cart</td>

            <td></td>

            <td>Y</td>

            <td>Not Implemented</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td>Fill In Address Line 1, Fill In Address Line 2, Fill In Address Line 3</td>

            <td></td>

            <td>Y</td>

            <td>Not Implemented</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td><span>Same Billing and Shipping Address, Click CC
            Autoselector</span></td>

            <td><span></span></td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>
    </tbody>
</table>