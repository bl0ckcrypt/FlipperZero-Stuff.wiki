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

## **💱 <u>(GET)</u> Search API <sup>1.3</sup>** 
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

## **💱 <u>(GET)</u> Product API <sup>1.4</sup>** 
> This API endpoint allows you to fetch detailed information about product using it's _id/slug

Request Url: `https://www.bitrefill.com/api/omni?q={query}&country={country}&hl=en&s=1&s_oos_last=1&limit={limit}&skip=0&src=browse&rec=1&prefcc=1&do_recommend=1`
<br>Request Method: `GET`
<br>Customizable Parameters: `{query}` - your search query, `{country}` - 2 letter country code, `{limit}` - by default 30

Example Responses:
<br>🟢 **200 Response**
<br>`{"countries":[],"products":[{"_id":"instacart-usa","_noIos":false,"_priceRange":"$25 - $250","_ratingValue":5,"_reviewCount":8,"baseName":"Instacart","billCategories":[],"cashbackDisabled":true,"cashbackPercentage":0,"cashbackPercentageFinal":0,"categories":["ecommerce","groceries","food"],"countries":["US"],"countryCode":"US","currency":"USD","discountBackground":"#2BA556","discountForeground":"","discountPercentage":0,"iconBackground":"#F9F1E4","iconImage":"2024_icons/instacart_symbol","iconNoMargin":true,"iconPreview":"data:image/webp;base64,UklGRrIAAABXRUJQVlA4IKYAAAAwBQCdASoYABgAP1mixl0yK6ekqAgCQCsJbACdMzRCmBQ4ywYZGTNtHaKNrCVhzEIUMAD+0y2t2ET3fsIRktdQ+Q56La9CFmJliwSW5yyNoDpyZsK944s/D5u8Y3pgZGFZSpruZ2ykl5igiE8cKYx88bfGNGQWcC9eaUP7CKdvS4SBcrcLK8Y6HDqGL+9MFDR2Cubr04vyGpLrkaFqkRXyq3Nkw4AA","iconVersion":1720620555,"isIconSvgPreferred":true,"isLogoSvgPreferred":true,"isRanged":true,"label":"","logoBackground":"#F9F1E4","logoImage":"2024_logos/instacart_logo","logoNoMargin":false,"logoVersion":1722938285,"name":"Instacart USA","range":{"purchaseFeeEur":0.22010925,"purchaseFeeUsd":0.24999999999999997},"redemptionMethods":[],"slug":"instacart-usa","type":"giftcards","usageMethods":[],"usps":[],"snippet":"<mark>Instacart</mark>"}],"categories":{"giftcards":["all-gift-cards","apparel","automobiles","cruises","ecommerce","electronics","entertainment","experiences","flights","food","food-delivery","games","gifts","groceries","health-beauty","home","multi-brand","music","other","payment-cards","pets","pharmacy","restaurants","retail","streaming","top-products","travel","utility-bills","voip"],"refills":["refill","data","pin","bundles","dth"],"bills":["all-bills","auto-loans","banking","bill","catalog-sales","cemeteries-funerals","club-membership","commission-businesses","credit-card","education","financial-services","healthcare","hoa-rent","installment-payments","insurance","internet-cable-tv","mortgages-home-equity","mortgages-property-management","phone","press","sanitation","security-monitoring","taxes","water-electricity-gas"],"esims":["esim"],"crypto-utils":["bitcoin"]},"totalCount":4,"storefront":[],"services":[]}`

<br>🟡 **200 Response | No product found for the provided query**
<br> `{"countries":[],"products":[],"categories":{"giftcards":["all-gift-cards","apparel","automobiles","cruises","ecommerce","electronics","entertainment","experiences","flights","food","food-delivery","games","gifts","groceries","health-beauty","home","multi-brand","music","other","payment-cards","pets","pharmacy","restaurants","retail","streaming","top-products","travel","utility-bills","voip"],"refills":["refill","data","pin","bundles","dth"],"bills":["all-bills","auto-loans","banking","bill","catalog-sales","cemeteries-funerals","club-membership","commission-businesses","credit-card","education","financial-services","healthcare","hoa-rent","installment-payments","insurance","internet-cable-tv","mortgages-home-equity","mortgages-property-management","phone","press","sanitation","security-monitoring","taxes","water-electricity-gas"],"esims":["esim"],"crypto-utils":["bitcoin"]},"totalCount":0,"storefront":[],"services":[]}`
***
🔎**Useful Data**: `_id` - internal name of product, `_priceRange` - the price range of the product, `_ratingValue` - rating from 0 to 5, `iconPreview` - product icon preview, `totalCount` - number of products found for the query
<br><br><br>

