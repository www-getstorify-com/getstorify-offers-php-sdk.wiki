(Since v1.x)

getStore_With_Live_Offers - This method will fetch all the ACTIVE stores of the user with LIVE offers.

## Parameters:

* storeid
* storename
* city
* citylocation
* page
* pagelimit

## Fetch stores with LIVE offers

Just call the `getStore_With_Live_Offers()` method.

Note! You will get first few LIVE offers from your ACTIVE stores.

### Example

```php
$liveOffersResult = $GetStorifyOffersObj->getStore_With_Live_Offers();
```


