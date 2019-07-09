(Since v1.x)

getLivePopularOffer - This method will fetch all the LIVE popular offers of ACTIVE stores of a user.

## Parameters:

* storeid
* offerid
* offertitle
* offerstatus
* store_city
* store_citylocation
* page
* pagelimit

## Fetch live popular offers

Just call the `getLivePopularOffer()` method.

Note! You will get first few LIVE popular offers from your account on getStorify.

### Example

```php
$offersResult = $GetStorifyOffersObj->getLivePopularOffer();
```