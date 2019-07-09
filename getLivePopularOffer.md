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

## Fetch live popular offers of a specific store

Pass the `storeid` to fetch LIVE popular offers of a specific store.

### Example

Fetch LIVE popular offers of a store having id `gsStore1`.

```php
$offersResult = $GetStorifyOffersObj->getLivePopularOffer(
  $storeid = "gsStore1"
);
```

