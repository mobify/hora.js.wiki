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

ie. If the first swipe on a PDP carousel is on slide #4, it will show up as: **Carousel - PDP > First Swipe > Slide #4**

eg. Cart > Add item

eg. Checkout > Navigate

eg. Filters - PLP > Change > Size

eg. Orientation > Change > Landscape to Portrait 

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

            <td><span style="color: rgb(0,51,102);">Change</span></td>

            <td><span style="color: rgb(0,51,102);">Landscape to Portrait,
            Portrait to Landscape</span></td>

            <td>N</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>
                <p>Carousel - X</p>

                <p>X = Home, PDP, Related</p>
            </td>

            <td>Swipe, Move, Click, Icon, Zoom</td>

            <td>Slide #1 to Slide #n</td>

            <td>Y</td>

            <td>metric15 (Custom 1): 0 or 1 (1 = first item)</td>
        </tr>

        <tr>
            <td>
                <p>&nbsp;</p>
            </td>

            <td>Load, View All Slides</td>

            <td>1 Total</td>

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

            <td>Up, Down, Top, Bottom</td>

            <td>(content title)</td>

            <td>Y</td>

            <td></td>
        </tr>

        <tr>
            <td>Error</td>

            <td>Generic, Console, Alert, Unsuccessful Submission, Unsuccessful Add to Cart, Unsuccessful Place Order</td>

            <td>(error message)</td>

            <td>N</td>

            <td>&nbsp;</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td>Page Not Found*</td>

            <td>(url)</td>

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

            <td>Add Item</td>

            <td>Fixed Click from PDP, Fixed Click from PLP, Fixed Click
            from Cart, Static Click from PDP, Static Click from PLP, Static
            Click from Cart, Click from Mini-Cart</td>

            <td>Y</td>

            <td>metric15 (Custom 1): 0 or 1 (1 = viewed all product gallery slides)</td>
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

            <td>Change Quantity*</td>

            <td>Increase, Decrease</td>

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
                <p>Change: X (X = Size, Color, Brand, etc)</p>
            </td>

            <td>(amount)</td>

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

            <td>Change</td>

            <td>List View to Grid View, Grid View to List View</td>

            <td>N</td>

            <td>Not implemented</td>
        </tr>

        <tr>
            <td>Reviews*</td>

            <td>Scroll to Reviews, Read Review, Click Review</td>

            <td>10 Seconds, 30 Seconds, 60 Seconds, More Than 60
            Seconds</td>

            <td>N</td>

            <td>Not implemented</td>
        </tr>

        <tr>
            <td>Checkout*</td>

            <td>Start</td>

            <td>Click From PDP, Click From Cart, Click From Mini-Cart</td>

            <td>Y</td>

            <td>Not Implemented</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td>Fill In Address</td>

            <td>Line 1, Line 2, Line 3</td>

            <td>Y</td>

            <td>Not Implemented</td>
        </tr>

        <tr>
            <td>&nbsp;</td>

            <td><span>Same Billing and Shipping Address, Click CC
            Autoselector</span></td>

            <td><span>Yes, No</span></td>

            <td>Y</td>

            <td>&nbsp;</td>
        </tr>
    </tbody>
</table>

## Create your own segments

Let's say you want to create your own segment. What you need to do is go to **Audience -> Overview** and you should see this:

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/n6_3b9pp.png)

Click on **Add Segment**. You will see a list of existing segments, but for now click the **New Segment** button on the top left:

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/qid_7qz5.png)

When you are there, give the segment a title in the form: **Insights - Something Descriptive Here**. Then go to the **Sequences** area:

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/7oq-qqib.png)

Here, type **event** to find the most used dimensions: Event Category, Event Action, and Event Label. 

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/d0sve5fm.png)

Let's say the Event Category *exactly matches* Cart, then click **AND**:

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/5unz3-us.png)

Then let's choose Event Action *exactly matches* Add Item. Now this is pretty good, because we can see how many times an item has been added to cart. But let's say we want to know if they first viewed all the carousel slides. Well that event happens to have a Custom Metric 1 to signify that. In this case, 1 means all carousel slides were viewed, and 0 means they were not. Think of 1 as true, and 0 as false. So let's do that:

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/clkfj_96.png)

And let's use *per hit = 1*:

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/7u0prep9.png)

Now click **Save** below.

You will notice the segment we created is completely flat. 

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/1m1ywtor.png)

That's because it shows the graph in comparison to other segments, and we are including **All Sessions**. So let's remove that. 

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/n831iys5.png)

Now we can see it on the graph: 

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/5573rfzs.png)
