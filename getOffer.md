(Since v1.x)

getOffer - This method will fetch all the offers of ACTIVE stores of a user.

## Parameters:

* storeid
* offerid
* offertitle
* offerstatus
* store_city
* store_citylocation
* page
* pagelimit

## Fetch offers

Just call the `getOffer()` method.

Note! You will get first few offers (LIVE, EXPIRED) from your account on getStorify.

### Example

```php
$offersResult = $GetStorifyOffersObj->getOffer();
```

