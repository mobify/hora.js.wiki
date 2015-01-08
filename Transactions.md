## 3.1. Sending Transactions

Hora.js makes it easy to send transaction data to Google Analytics. 

To send a transaction with no product data:

```js
Hora.transaction.send('1234', 'Acme Clothing', {
    revenue: 11.99,
    shipping: 5,
    tax: 1.29,
    currency: 'USD'
}, []);
```

See the [[definition of Hora.transaction here|API#horatransaction]].

Lets go over these parameters. The first parameter, `'1234'`, is the order ID. The second parameter, `'Acme Clothing'`, is the store name. The third parameter is the object with the data for the order totals. The fourth parameter is the array of product data.

To send a transaction with product data:

```js
Hora.transaction.send(
    '1234',
    'Acme Clothing',
    {
        revenue: 11.99,
        shipping: 5,
        tax: 1.29,
        currency: 'USD'
    },
    [
        {
            name: 'Fluffy Pink Bunnies',
            sku: 'DD23444',
            category: 'Party Toys',
            price: 11.99,
            quantity: 1
        },
        {
            name: 'Fluffy Ducks',
            sku: 'DD23445',
            category: 'Party Toys',
            price: 11.99,
            quantity: 1
        },
        {
            name: 'Fluffy Snails',
            sku: 'DD23446',
            category: 'Party Toys',
            price: 11.99,
            quantity: 1
        }
    ]); 
```

## 3.2. Verifying Transaction Requests (using DevTools)

First go to the page you want to verify. Once you are there, open Dev Tools with `ALT + CMD + I` or `View -> Developer -> Developer Tools`.

Once there, it should look like this: 
![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/n6j_2fu4.png)

Now go to the Network tab, filter by `collect`, and click on each of the results:

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/_2d5776k.png)

Here you will see a bunch of parameters that are being sent to Google Analytics. They may seem a bit cryptic, but mostly you just want to verify one of the HTTP requests is sending the data you send in the function calls. So click through and look for that. eg. If you send an order total of `11.99` with a store name of `Acme Clothing`, you want to see that. If you want to know what each of the parameters means, we recommend using the Google Analytics Debugger extension (explained below).

## 3.3 Verifying Transaction Requests (using Google Analytics Debugger)

First go here and download the Google Chrome extension: [Google Analytics Debugger](https://chrome.google.com/webstore/detail/google-analytics-debugger/jnkmfdileelhofjcijamephohjechhna?hl=en)

When you've installed that extension. Click the icon in the top right of the browser to enable it:

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/qrq3sowm.png)

Then go to the page you'd like to verify, and let the transaction send. You should see the nicely formatted data show up in your DevTools console log.

![ss](https://dl.dropboxusercontent.com/spa/86b2hib1ynrax3b/xgzlm2it.png)