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

## Fetch offers of a specific store

Pass the `storeid` to fetch the offers of a specific store.

### Example

Fetch offers of a store having id `gsStore1`.

```php
$offersResult = $GetStorifyOffersObj->getOffer(
  $storeid = "gsStore1"
);
```






