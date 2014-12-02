Hora.js is a convenient and simple wrapper for sending Mobify Analytics events (which are custom Google Analytics events). Everything you need to get started and figure out Hora is here. Because creepers gonna creep. Prepare yourself.

| ![Creeper](https://s3.amazonaws.com/uploads.hipchat.com/15359/425065/PbAANygwM20lNpS/hora.png) |
|-----|

## Table of Contents
**1. [[Getting Started]]**

* 1.1. [[Installation|Getting-Started#11-installation]]
* 1.2. [[Adding to Project|Getting-Started#12-adding-to-project]]
* 1.3. [[Supported Features|Getting-Started#13-supported-features]]

**2. [[Interactions|Interactions]]**

* 2.1. [[Basic Interactions|Interactions#21-basic-interactions]]
* 2.2. [[Tracking Sidebar Open/Close|Interactions#22-tracking-sidebar-openclose]]
* 2.3. [[Tracking Carousel Interactions|Interactions#23-tracking-carousel-interactions]]
* 2.4. [[Tracking Accordion Interactions|Interactions#24-tracking-accordion-interactions]]

**3. [[Transactions|Transactions]]**

* 3.1. [[Sending Transactions|Transactions#sending-transactions]]
* 3.2. [[Verifying Transaction Requests (using DevTools)|Transactions#32-verifying-transaction-requests-using-devtools]]
* 3.3. [[Verifying Transaction Requests (using Google Analytics Debugger)|Transactions#33-verifying-transaction-requests-using-google-analytics-debugger]]

**4. [[Analytics|Analytics]]**

* 4.1. [[Getting Started|Analytics#current-events]]
* 4.2. [[Download Package|Analytics#download]]
* 4.3. [[Dashboard|Analytics#dashboard]]
* 4.4. [[Current Events|Analytics#current-events]]
* 4.5. [[Current Segments|Analytics#current-segments]]

**5. [[Insights|Insights]]**

* 5.1. [[Questions|Insights#questions]]

| Have a UX question? [[Submit it here|Submit-an-Insight]] and we'll give you our insight |
|-----|

**6. [[API|API]]**

* 6.1. [[init|API#horainit]]
* 6.2. [[send|API#horasend]]
* 6.3. [[proxyClassicAnalytics|API#horaproxyclassicanalytics]]
* 6.4. [[proxyUniversalAnalytics|API#horaproxyuniversalanalytics]]
* 6.5. [[orientation|API#horaorientation]]
 * 6.5.1. [[change|API#horaorientationchange]]
* 6.6. [[carousel|API#horacarousel]]
 * 6.6.1. [[load|API#horacarouselload]]
 * 6.6.2. [[swipe|API#horacarouselswipe]]
 * 6.6.3. [[zoom|API#horacarouselzoom]]
 * 6.6.4. [[slideClick|API#horacarouselslideClick]]
 * 6.6.5. [[arrowClick|API#horacarouselarrowClick]]
* 6.7. [[accordion|API#horaaccordion]]
 * 6.7.1. [[load|API#horaaccordionload]]
 * 6.7.2. [[open|API#horaaccordionopen]]
 * 6.7.3. [[close|API#horaaccordionclose]]
* 6.8. [[cart|API#horacart]]
 * 6.8.1. [[addItem|API#horacartadditem]]
 * 6.8.2. [[removeItem|API#horacartremoveitem]]
* 6.9. [[minicart|API#horaminicart]]
 * 6.9.1. [[enableEdit|API#horaminicartenableedit]]
 * 6.9.2. [[disableEdit|API#horaminicartdisableedit]]
 * 6.9.2. [[changeQuantity|API#horaminicartchangequantity]]
* 6.10. [[search|API#horasearch]]
 * 6.10.1. [[toggle|API#horasearchtoggle]]
* 6.11. [[newsletter|API#horanewsletter]]
 * 6.11.1. [[click|API#horanewsletterclick]]
* 6.12. [[pagination|API#horapagination]]
 * 6.12.1. [[click|API#horapaginationclick]]
* 6.13. [[footer|API#horafooter]]
 * 6.13.1. [[click|API#horafooterclick]]
* 6.14. [[breadcrumb|API#horabreadcrumb]]
 * 6.14.1. [[click|API#horabreadcrumbclick]]
* 6.15. [[backToTop|API#horabacktotop]]
 * 6.15.1. [[click|API#horabacktotopclick]]
* 6.16. [[sidebar|API#horasidebar]]
 * 6.16.1. [[open|API#horasidebaropen]]
 * 6.16.2. [[close|API#horasidebarclose]]
* 6.17. [[sideGuide|API#horasideguide]]
 * 6.17.1. [[open|API#horasideguideopen]]
* 6.18. [[filters|API#horafilters]]
 * 6.18.1. [[toggle|API#horafilterstoggle]]
* 6.19. [[pagination|API#horapagination]]
 * 6.19.1. [[click|API#horapaginationclick]]
* 6.20. [[error|API#horaerror]]
 * 6.20.1. [[generic|API#horaerrorgeneric]]
 * 6.20.2. [[console|API#horaerrorconsole]]
 * 6.20.3. [[unsuccessfulSubmission|API#horaerrorunsuccessfulsubmission]]
 * 6.20.4. [[unsuccessfulAddToCart|API#horaerrorunsuccessfuladdtocart]]
 * 6.20.5. [[unsuccessfulPlaceOrder|API#horaerrorunsuccessfulplaceorder]]
* 6.21. [[scroll|API#horascroll]]
 * 6.21.1. [[up|API#horascrollup]]
 * 6.21.2. [[down|API#horascrolldown]]
 * 6.21.3. [[top|API#horascrolltop]]
 * 6.21.4. [[bottom|API#horascrollbottom]]
* 6.22. [[color|API#horacolor]]
 * 6.22.1. [[change|API#horacolorchange]]
* 6.23. [[quantity|API#horaquantity]]
 * 6.23.1. [[change|API#horaquantitychange]]
* 6.24. [[size|API#horasize]]
 * 6.24.1. [[change|API#horasizechange]]
* 6.25. [[navigation|API#horanavigation]]
 * 6.25.1. [[click|API#horanavigationclick]]
* 6.26. [[emailFriend|API#horaemailfriend]]
 * 6.26.1. [[open|API#horaemailfriendopen]]
* 6.27. [[emailMeBack|API#horaemailmeback]]
 * 6.27.1. [[open|API#horaemailmebackopen]]
* 6.28. [[reviews|API#horareviews]]
 * 6.28.1. [[read|API#horareviewsread]]
* 6.29. [[transaction|API#horatransaction]]
 * 6.29.1. [[send|API#horatransactionsend]]