<div align="center">
<h1> [1.1] Bitrefill Shop API's <br><br></h1>
Bitrefill is secured with Cloudflare. You may need to bypass Cloudflare.
</div>

## **💱 <u>(GET)</u> Current Exchange Rates <sup>1.2</sup>** 
> This API endpoint allows you to fetch Bitrefill's exchange rates for FIAT/Crypto.

Request Url: `https://www.bitrefill.com/api/accounts/fx_rates`
<br>Request Method: `GET`

Example Responses:
<br>🟢 **200 Response**
<br>`{"BTC":{"USD":84957.81072353841,"EUR":74800,"BTC":1},"SAT":{"USD":0.0008495781072353841,"EUR":0.000748,"BTC":1.0060284254296445e-8},"LTC":{"USD":78.58597491927303,"EUR":69.19,"BTC":0.000925},"DOGE":{"USD":0.16651730901813527,"EUR":0.146608,"BTC":0.00000196},"ETH":{"USD":1664.3235120741174,"EUR":1465.3319999999999,"BTC":0.01959},"DASH":{"USD":21.16608283899525,"EUR":18.635402476516465,"BTC":0.00024913639674487253},"USDT":{"USD":1.0006821059098823,"EUR":0.8810375512809792,"BTC":0.000011778576888783144},"USDC":{"USD":1.0006821059098823,"EUR":0.8810375512809792,"BTC":0.000011778576888783144},"USD":{"USD":1,"EUR":0.880437,"BTC":0.000011770548128342246},"EUR":{"USD":1.1357996086034547,"EUR":1,"BTC":0.00001336898395721925},"GBP":{"USD":1.3082001912588679,"EUR":1.151787851791384,"BTC":0.000015398233312719036},"CAD":{"USD":0.7213185703465936,"EUR":0.6350755581202439,"BTC":0.000008490314948131602},"INR":{"USD":0.011631538451249023,"EUR":0.010240836819402336,"BTC":1.3690958314709005e-7},"AUD":{"USD":0.6284999591475027,"EUR":0.5533546185319498,"BTC":0.000007397789017806815},"BNB":{"USD":599.7409740844604,"EUR":528.0341440000001,"BTC":0.007059280000000001},"SOL":{"USD":130.25561624511462,"EUR":114.681864,"BTC":0.00153318},"BRL":{"USD":0.17044776628202288,"EUR":0.15006852000204537,"BTC":0.000002006263636390981}}`
<br><br><br>

## **🔍 <u>(GET)</u> Search API <sup>1.3</sup>** 
> This API endpoint allows you to search through Bitrefill's products using search query.

Request Url: `https://www.bitrefill.com/api/omni?q={query}&country={country}&hl=en&s=1&s_oos_last=1&limit={limit}&skip=0&src=browse&rec=1&prefcc=1&do_recommend=1`
<br>Request Method: `GET`
<br>Customizable Parameters: `{query}` - your search query, `{country}` - 2 letter country code, `{limit}` - by default 30

Example Responses:
<br>🟢 **200 Response**
<br>`{"countries":[],"products":[{"_id":"instacart-usa","_noIos":false,"_priceRange":"$25 - $250","_ratingValue":5,"_reviewCount":8,"baseName":"Instacart","billCategories":[],"cashbackDisabled":true,"cashbackPercentage":0,"cashbackPercentageFinal":0,"categories":["ecommerce","groceries","food"],"countries":["US"],"countryCode":"US","currency":"USD","discountBackground":"#2BA556","discountForeground":"","discountPercentage":0,"iconBackground":"#F9F1E4","iconImage":"2024_icons/instacart_symbol","iconNoMargin":true,"iconPreview":"data:image/webp;base64,UklGRrIAAABXRUJQVlA4IKYAAAAwBQCdASoYABgAP1mixl0yK6ekqAgCQCsJbACdMzRCmBQ4ywYZGTNtHaKNrCVhzEIUMAD+0y2t2ET3fsIRktdQ+Q56La9CFmJliwSW5yyNoDpyZsK944s/D5u8Y3pgZGFZSpruZ2ykl5igiE8cKYx88bfGNGQWcC9eaUP7CKdvS4SBcrcLK8Y6HDqGL+9MFDR2Cubr04vyGpLrkaFqkRXyq3Nkw4AA","iconVersion":1720620555,"isIconSvgPreferred":true,"isLogoSvgPreferred":true,"isRanged":true,"label":"","logoBackground":"#F9F1E4","logoImage":"2024_logos/instacart_logo","logoNoMargin":false,"logoVersion":1722938285,"name":"Instacart USA","range":{"purchaseFeeEur":0.22010925,"purchaseFeeUsd":0.24999999999999997},"redemptionMethods":[],"slug":"instacart-usa","type":"giftcards","usageMethods":[],"usps":[],"snippet":"<mark>Instacart</mark>"}],"categories":{"giftcards":["all-gift-cards","apparel","automobiles","cruises","ecommerce","electronics","entertainment","experiences","flights","food","food-delivery","games","gifts","groceries","health-beauty","home","multi-brand","music","other","payment-cards","pets","pharmacy","restaurants","retail","streaming","top-products","travel","utility-bills","voip"],"refills":["refill","data","pin","bundles","dth"],"bills":["all-bills","auto-loans","banking","bill","catalog-sales","cemeteries-funerals","club-membership","commission-businesses","credit-card","education","financial-services","healthcare","hoa-rent","installment-payments","insurance","internet-cable-tv","mortgages-home-equity","mortgages-property-management","phone","press","sanitation","security-monitoring","taxes","water-electricity-gas"],"esims":["esim"],"crypto-utils":["bitcoin"]},"totalCount":4,"storefront":[],"services":[]}`

<br>🟡 **200 Response | No product found for the provided query**
<br> `{"countries":[],"products":[],"categories":{"giftcards":["all-gift-cards","apparel","automobiles","cruises","ecommerce","electronics","entertainment","experiences","flights","food","food-delivery","games","gifts","groceries","health-beauty","home","multi-brand","music","other","payment-cards","pets","pharmacy","restaurants","retail","streaming","top-products","travel","utility-bills","voip"],"refills":["refill","data","pin","bundles","dth"],"bills":["all-bills","auto-loans","banking","bill","catalog-sales","cemeteries-funerals","club-membership","commission-businesses","credit-card","education","financial-services","healthcare","hoa-rent","installment-payments","insurance","internet-cable-tv","mortgages-home-equity","mortgages-property-management","phone","press","sanitation","security-monitoring","taxes","water-electricity-gas"],"esims":["esim"],"crypto-utils":["bitcoin"]},"totalCount":0,"storefront":[],"services":[]}`
***
🔎**Useful Data**: `_id` - internal name of product, `_priceRange` - the price range of the product, `_ratingValue` - rating from 0 to 5, `iconPreview` - product icon preview, `totalCount` - number of products found for the query, `name` -  product name
<br><br><br>

## **📦 <u>(GET)</u> Product API <sup>1.4</sup>** 
> This API endpoint allows you to fetch detailed information about product using it's _id/slug

Request Url: `https://www.bitrefill.com/api/product/{product id}`
<br>Request Method: `GET`
<br>Customizable Parameters: `{product id}` - product _id or slug

Example Responses:
<br>🟢 **200 Response**
<br>`{ "_id": "instacart-usa", "slug": "instacart-usa", "name": "Instacart USA", "baseName": "Instacart", "noIndex": false, "logoBackground": "#F9F1E4", "logoForeground": "#003D29", "isLogoSvgPreferred": true, "logoVersion": 1722938285, "logoImage": "2024_logos/instacart_logo", "logoPreview": "data:image/logopreview", "iconPreview": "data:image/logopreview", "iconVersion": 1720620555, "iconImage": "2024_icons/instacart_symbol", "iconBackground": "#F9F1E4", "iconForeground": "#003D29", "iconNoMargin": true, "isIconSvgPreferred": true, "type": "ecommerce", "categories": [ "ecommerce", "groceries", "food" ], "stats": { "popularity": 3.45049504950495, "packageSize": 136.86 }, "countryStat": { "US": 2321.625, "XX": 1048.31428571428 }, "countryCode": "US", "countries": [ "US" ], "recipientType": "none", "isPinBased": true, "outOfStock": false, "ratings": { "reviewCount": 8, "ratingValue": 5, "ratingCount": 11, "scoreDistribution": [0, 0, 0, 0, 11], "reviews": [ { "id": "673d6ce386a944c70f3be752", "content": "10% off, took under 5 minutes, worked on Instacart immediately!\r\n\r\nWhat’s not to love?", "score": 5, "scoreMax": 5, "authorName": "Excellent Value", "createdTime": "2024-08-01T21:52:20.000Z", "source": "testfreaks", "author": "Excellent Value", "extract": "10% off, took under 5 minutes, worked on Instacart immediately!\r\n\r\nWhat’s not to love?", "score_max": 5, "date": "2024-08-01", "feedback_url": "https://reviews.testfreaks.com/reviews/54b1eb55b47f873e/feedback" }, { "id": "673d6df786a944c70f3c0a39", "content": "First time I try this service.\r\nI got the gift card right after the confirmation of my payment in ETH.\r\n\r\nThank you.", "score": 5, "scoreMax": 5, "authorName": "Yuyos", "createdTime": "2021-08-06T01:04:06.000Z", "source": "testfreaks", "author": "Yuyos", "extract": "First time I try this service.\r\nI got the gift card right after the confirmation of my payment in ETH.\r\n\r\nThank you.", "score_max": 5, "date": "2021-08-06", "feedback_url": "https://reviews.testfreaks.com/reviews/a18ef68d983ed0dd/feedback" } ] }, "packages": [ { "display": null, "value": "25", "eurValue": 22.010925, "amount": 25, "eurPrice": 22.07, "usdPrice": 25.07, "prices": { "EUR": 2207, "GBP": 1916.1514827296, "LTC": 31579548.3987787 } }, { "display": null, "value": "50", "eurValue": 44.02185, "amount": null, "eurPrice": 44.24, "usdPrice": 50.25, "prices": { "EUR": 4424, "GBP": 3840.98511988933, "LTC": 63302184.9189836, "ETH": 31251.2891863193, } } } ], "isRanged": true, "range": { "min": 25, "max": 250, "step": 0.01, "customerEurPriceRate": 0.880437, "customerUsdPriceRate": 1, "eurValueRate": 1, "purchaseFeeEur": 0.22010925, "purchaseFeeUsd": 0.25, "rates": { "EUR": 88.0437, "GBP": 76.4409, "LTC": 1259800.76364184 }, "fees": { "EUR": 22.010925, "GBP": 19.110225, "LTC": 314950.190910461 } }, "currency": "USD", "terms": "Terms of the Product", "termsLink": "https://www.instacart.com/", "languages": { "en": true, "ru": false, "fr": true, "es": true }, "descriptions": { "en": "Description IN EU", "fr": "Description in FR", "ru": "Description in RUS." }, "subtitles": { "en": "Subtitles in EU", "es": "Subtitles in ES" }, "instructions": { "en": "Intructions in EN", "es": "Intructions in ES" }, "redemptionMethods": [], "relatedX": [ { "_id": "doordash-usa", "logoImage": "2024_logos/doordash-svg", "name": "DoorDash USA", "slug": "doordash-usa", "logoBackground": "#F44322", "logoPreview": "logopreview", "iconPreview": "iconpreview", "cashbackDisabled": true, "discountBackground": "#002b28", "logoVersion": 1724690236, "countries": [ "US" ], "type": "food", "countryCode": "US", "categories": [ "food", "restaurants", "food-delivery" ], "isRanged": true, "range": { "min": 15, "max": 200, "step": 0.01, "customerEurPriceRate": 0.880437, "customerUsdPriceRate": 1, "eurValueRate": 1, "purchaseFeeEur": 0.22010925, "purchaseFeeUsd": 0.25 }, "currency": "USD", "_ratingValue": 4.9, "_reviewCount": 20, "_priceRange": "$15 - $200", "_expandedCC": { "US": 1 }, "_sortOrderCC": { "US": 0.672793470606053, "XX": 0.309593198209266, "CA": 0.0322499006055897 } ], "keywords": [ "order from target", "order from costco" ], "cashbackDisabled": true, "discountBackground": "#2BA556", "brand": { "name": "Instacart", "slug": "instacart", "products": { "CA": { "instacart-ca": "Instacart Canada" }, "US": { "instacart-usa": "Instacart USA" } } }, "_ratingValue": 5, "_reviewCount": 8, "_priceRange": "$25 - $250", "_expandedCC": { "US": 1 } }`

<br>🟡 **200 Response | No product found for the provided query**
<br> `{"status":"not_found","message":"Operator not found"}`
***
🔎**Useful Data**: `popularity` - the product popularity, `reviews` - all of the product's reviews with links to testfreaks.com, `packages` - all of the possible denominations for the product, `descriptions`/`subtitles`/`instructions` - text's for describing the product in many languages, `relatedX` - related products to the product
<br><br><br>

## **🛒 <u>(POST)</u> Add to Cart API <sup>1.5</sup>** 
> This API endpoint allows you to add product/s into the cart.

Request Url: `https://www.bitrefill.com/api/accounts/cart?currency={currency}&localFiatCurrency={currency}`
<br>Request Method: `POST`
<br>Customizable Parameters: `{currency}` - currency with which you will buy the product

Example Responses:
<br>🟢 **200 Response**
<br>`{ "cart_id": "5dd42df4-10a1-48f0-a324-2ce5193b4c4b", "cart_items": [ { "id": "67fbc51a160ade9050bd2bb1", "operator": { "_id": "instacart-usa", "slug": "instacart-usa", "name": "Instacart USA", "countryCode": "US", "type": "ecommerce", "isPinBased": true, "recipientType": "none", "descriptions": { "en": "Description IN EU", "fr": "Description IN FR", }, "instructions": { "en": "Subtitles in EU", "es": "Subtitles in ES" }, "categories": [ "ecommerce", "groceries", "food" ], "countries": [ "US" ], "isRanged": true, "currency": "USD", "terms": "Terms of the Product", "range": { "min": 25, "max": 250, "step": 0.01, "customerEurPriceRate": 0.880437, "customerUsdPriceRate": 0.9999999999999999, "eurValueRate": 1, "purchaseFeeEur": 0.22010925, "purchaseFeeUsd": 0.24999999999999997 }, "packages": [ { "display": null, "value": "25", "eurValue": 22.010925, "amount": 25, "eurPrice": 22.07, "usdPrice": 25.07 }, { "display": null, "value": "250", "eurValue": 220.10925, "amount": null, "eurPrice": 220.32, "usdPrice": 250.25 } ], "iconVersion": 1720620555, "logoVersion": 1722938285, "logoImage": "2024_logos/instacart_logo", "iconImage": "2024_icons/instacart_symbol", "subtitles": { "en": "Subtitles in EN", "es": "Subtitles in ES" }, "termsLink": "https://www.instacart.com/", "enabled_by_admin": true, "logoBackground": "#F9F1E4", "logoForeground": "#003D29", "iconNoMargin": true, "iconBackground": "#F9F1E4", "iconForeground": "#003D29", "keywords": [ "order from target", "food delivery" ], "redemptionMethods": [], "cloudinary": { "logo": { "bytes": 4629, "phash": null, "width": 150, "format": "svg", "height": 24, "version": 1722938285, "createdAt": "2024-08-06T09:58:05Z", "etag": "2a175bd0bb3b618208880a384c41c8" } }, "languages": { "en": true, "ru": false } }, "operator_slug": "instacart-usa", "value": "50", "count": 1, "isGift": false, "currency": "USD", "unitPriceInPaymentCurrency": 4403, "payment_methods_info": { "ethereum": { "price": 31898, "subtotal": 31898, "serviceFeeAmount": 0, "serviceFeeFinalAmount": 0, "paymentCostAmount": 0, "paymentCurrency": "ETH", "fxRates": [ { "from": "USD", "to": "ETH", "rate": 0.0006379327678919239 } ] }, "eth_base": { "price": 31898, "subtotal": 31898, "serviceFeeAmount": 0, "serviceFeeFinalAmount": 0, "paymentCostAmount": 0, "paymentCurrency": "ETH", "fxRates": [ { "from": "USD", "to": "ETH", "rate": 0.0006379327678919239 } ] } } } ], "coupon_info": null, "payment_methods": [ "checkout_card", "apple_pay", "solana" ], "balance_only": false, "payment_methods_info": { "ethereum": { "price": 31898, "subtotal": 31898, "serviceFeeAmount": 0, "serviceFeeFinalAmount": 0, "paymentCostAmount": 0, "paymentCurrency": "ETH", "fxRates": [ { "from": "USD", "to": "ETH", "rate": 0.0006379327678919239 } ] }, "eth_base": { "price": 31898, "subtotal": 31898, "serviceFeeAmount": 0, "serviceFeeFinalAmount": 0, "paymentCostAmount": 0, "paymentCurrency": "ETH", "fxRates": [ { "from": "USD", "to": "ETH", "rate": 0.0006379327678919239 } ] } } }`

***
🔎**Useful Data**: `cart_id` - useful for future work with your saved cart, `terms` - product terms, `keywords` - product keywords (also in <sup>1.4</sup>, `payment_methods_info` - crypto & fiat prices for the product, `payment_methods` - all possible payments for the selected product
<br><br><br>

## **🧾 <u>(POST)</u> Create Invoice API <sup>1.6</sup>** 
> This API endpoint allows you to create invoice for your products.

Request Url: `https://www.bitrefill.com/api/accounts/invoice`
<br>Request Method: `POST`
<br>Request Payload: `{"cart_id":"{unique_card_id}","items":[{"operatorSlug":"{product_slug}","valuePackage":"{denomination}","count":{product_count},"isGift":false}],"affiliateId":null,"email":"{invoice_mail}","isSubscribing":true,"paymentMethod":"{payment_method}","unsealAll":false,"isLifiSwap":false,"is_batch":false,"is_embedded":false,"isQuickBuy":false,"user_source":"web","user_source_platform":"web","userTimezone":"Europe/Switzerland","security_token":"{security_token}"}`
<br>Customizable Parameters: `{unique_card_id}` - card ID, you can get it from request no.<sup>1.5</sup>, `{product_slug}` - product _id or slug, `{denomination}` - denomination of the card,  `{product_count}`, `{invoice_mail}`, `{security_token}` - one-time security token generated by Bitrefill. (not yet discovered how to get it)

Example Responses:
<br>🟢 **200 Response**
<br>`{
    "accessToken": "{access_token}",
    "id": "{access_id}",
    "cart_id": "{card_id}",
    "email": "{invoice_mail}",
    "hr_hashed_id": "adored_resolution",
    "paymentReceived": false,
    "invoiceTime": {invoice_time},
    "refunded": false,
    "subtotal": 33086188,
    "serviceFeeAmount": 0,
    "serviceFeeFinalAmount": 0,
    "fxRates": [
        {
            "from": "USD",
            "to": "LTC",
            "rate": 0.013234035171633315
        }
    ],
    "price": 33086188,
    "userPrice": 29943,
    "satoshiPrice": 29943,
    "usdPrice": 25.25,
    "eurPrice": 22.24,
    "sekPrice": 247.07,
    "expirationTime": 1744651586530,
    "invoiceTimeLeft": 3598676,
    "paymentMethod": "litecoin",
    "paidAmount": 0,
    "payment_currency": "LTC",
    "zeroConfStatus": "pending",
    "delivery_status": "not_delivered",
    "status": "unpaid",
    "refund": {
        "id": 0,
        "order_refunds": {},
        "invoice_refunds": [],
        "refundable": false,
        "available_refunds": {
            "invoice": [],
            "orders": []
        },
        "transactions": [],
        "has_dust_refund": false
    },
    "orders": [
        {
            "accessToken": "{access_token}",
            "allowRetry": true,
            "country": "international",
            "currency": "USD",
            "payment_method": "litecoin",
            "paymentMethod": "litecoin",
            "status": "created",
            "delivered": false,
            "id": "{access_id}",
            "email": "{invoice_mail}",
            "number": "",
            "createdTime": "2025-04-14T16:26:26.504Z",
            "operatorObject": {
                "categories": [
                    "travel"
                ],
                "countries": [
                    "XI"
                ],
                "countryBlacklist": [
                    "CA"
                ],
                "recipientType": "none",
                "subtitles": {
                    "en": "Subtiltes in EN"
                },
                "descriptions": {
                    "en": "Description in EN"
                },
                "instructions": {
                    "en": "Instructions in EN"
                },
                "logoVersion": 1722938284,
                "iconVersion": 1720620554,
                "packages": [
                    {
                        "display": null,
                        "value": "1000",
                        "eurValue": 880.274,
                        "amount": 1000,
                        "eurPrice": 880.28,
                        "usdPrice": 1000
                    }
                ],
                "slug": "{product_slug}",
                "name": "Hotels.com USD",
                "type": "travel",
                "countryCode": "XI",
                "isPinBased": true,
                "currency": "USD",
                "logoImage": "2024_logos/hotelscom_logo",
                "logoForeground": "#FFFFFF",
                "iconImage": "2024_icons/hotelscom_icon",
                "terms": "Terms",
                "range": {
                    "min": 10,
                    "max": 500,
                    "step": 0.01,
                    "customerEurPriceRate": 0.880274,
                    "customerUsdPriceRate": 1,
                    "eurValueRate": 1,
                    "purchaseFeeEur": null,
                    "purchaseFeeUsd": null
                },
                "enabled_by_admin": true,
                "languages": {
                    "en": true,
                    "ru": false
                },
                "termsLink": "terms",
                "keywords": [
                    "booking.com",
                    "travel"
                ],
                "iconForeground": "#111429",
                "logoBackground": "#191E3B",
                "iconNoMargin": true,
                "iconBackground": "#EF3247",
                "redemptionMethods": [],
                "cloudinary": {
                    "logo": {
                        "bytes": 7375,
                        "phash": null,
                        "width": 179,
                        "format": "svg",
                        "height": 40,
                        "version": 1722938284,
                        "createdAt": "2024-08-06T09:58:04Z",
                        "etag": "408fa37fc014167258a3a00f3bbe1f"
                    }
                }
            },
            "operator": "hotels_com-usa",
            "operatorResponse": "",
            "operatorType": "travel",
            "refunded": false,
            "refundable": false,
            "refundable_override": false,
            "summary": "Hotels.com USD 25 USD",
            "value": "25",
            "willRetry": false,
            "userPrice": 29943,
            "usdPrice": 25.25,
            "price": 33086188,
            "subtotal": 33086188,
            "serviceFeeAmount": 0,
            "serviceFeeFinalAmount": 0,
            "paymentCostAmount": 0,
            "finalFxRate": 0.013234035171633315,
            "sealed": true,
            "sealable": true,
            "invoice_id": "{invoice_id}",
            "spentHistory": [],
            "is_esim_topup": false,
            "shipping_info": {}
        }
    ],
    "isBatch": false,
    "binanceMerchantId": "201846594",
    "payment": {
        "address": "MT7PCuYfxEvFAhifTZvVDNsjm5vZKLyH2j",
        "satoshiPrice": 29943,
        "altcoinPrice": "0.33086188",
        "altBasePrice": 33086188
    },
    "estimations": {
        "cashback": 0,
        "rewards": null
    }
}`

***
🔎**Useful Data**: `address` - address to pay, `paymentMethod` - payment method (crypto, fiat), `altcoinPrice` - amount of the payment method.
<br><br><br>
## **💳 <u>(GET)</u> View Order API <sup>1.7</sup>** 
> This API endpoint allows you to view order's information by order ID.

Request Url: `https://www.bitrefill.com/api/accounts/order/{order_id}`
<br>Request Method: `GET`
<br>Customizable Parameters: `{order_id}` - order ID, 

Example Responses:
<br>🟢 **200 Response**
<br>`{
    "id": "{order_id}",
    "orderId": "{order_id}",
    "email": "{invoice_mail}",
    "number": "",
    "paymentReceived": true,
    "expired": false,
    "sent": true,
    "delivered": true,
    "operatorSlug": "{product_slug}",
    "value": "{value}",
    "valuePackage": "900",
    "operator": "flightgift-eu",
    "operatorType": "travel",
    "country": "eu",
    "currency": "EUR",
    "refunded": false,
    "refundable": false,
    "refundable_override": false,
    "operatorResponse": "",
    "price": 90000,
    "merchant_price": 90000,
    "satoshiPrice": 987277,
    "usdPrice": 927.5,
    "eurPrice": 900,
    "partialPayment": false,
    "btcPrice": "0.00387277",
    "itemDesc": "Flightgift EUR 900 EUR",
    "summary": "Flightgift EUR 900 EUR",
    "willRetry": false,
    "allowRetry": true,
    "invoiceId": "{invoice_id}",
    "invoiceTime": ,
    "invoiceTimeLeft": 0,
    "expirationTime": ,
    "paymentMethod": "bitcoin",
    "paidAmount": 30000,
    "commission": 0,
    "coinCurrency": "EUR",
    "zeroConfStatus": "pending",
    "status": "delivered",
    "sealed": false,
    "sealable": true,
    "spentHistory": [],
    "shipping_info": {},
    "accessToken": "{access_token_for_order}",
    "link": "https://www.bitrefill.com/order/{order_id}/access_token_for_order",
    "pinInfo": {
        "pin": "{gift_card_pin}",
        "other": "",
        "instructions": "Instructions in EN",
        "expirationTime": ""
    },
    "linkInfo": null,
    "operatorObject": {
        "categories": [
            "travel",
            "flights"
        ],
        "countries": [
            "XI"
        ],
        "recipientType": "none",
        "languages": {
            "en": true
        },
        "subtitles": {
            "en": "Subtitles in EN"
        },
        "descriptions": {
            "en": "Description in EN"
        },
        "instructions": {
            "en": "Instructions in EN"
        },
        "logoVersion": 1681490067,
        "iconVersion": 1720620667,
        "packages": [
            {
                "display": null,
                "value": "50",
                "eurValue": 50,
                "amount": null,
                "eurPrice": 50,
                "usdPrice": 56.77
            },
            {
                "display": null,
                "value": "100",
                "eurValue": 100,
                "amount": null,
                "eurPrice": 100,
                "usdPrice": 113.54
            }
        ],
        "slug": "{slug}",
        "name": "{product_name}",
        "isPinBased": true,
        "countryCode": "EU",
        "type": "travel",
        "logoImage": "{logo_image}",
        "currency": "EUR",
        "iconImage": "",
        "terms": "Terms",
        "range": {
            "min": 25,
            "max": 8815,
            "step": 1,
            "customerEurPriceRate": 1,
            "customerUsdPriceRate": 1.132,
            "eurValueRate": 1,
            "purchaseFeeEur": null,
            "purchaseFeeUsd": null
        },
        "enabled_by_admin": true,
        "termsLink": "terms",
        "logoNoMargin": true,
        "logoBackground": "#1c213b",
        "iconBackground": "#1B2246",
        "redemptionMethods": [],
        "iconForeground": "#ffffff",
        "cloudinary": {
            "logo": {
                "bytes": 144000,
                "phash": "498bf392c701fe2c",
                "width": 627,
                "format": "png",
                "height": 450,
                "version": 1681490067,
                "createdAt": "2023-04-14T16:34:27Z"
            }
        },
        "countryBlacklist": [
            "US"
        ]
    }
}`

<br>🟡 **200 Response | Order not found**
<br> `{"message":"Order not found","status":"not_found"}`
***
🔎**Useful Data**: `pin` - product PIN (for redemption purposes), `operatorSlug` - product slug, `itemDesc` - product description, `paymentMethod` - payment method used, `expirationTime` - giftcard expiration time  