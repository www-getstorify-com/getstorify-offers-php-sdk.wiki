(Since v1.x)

getStore - This will fetch stores of the user.

## Parameters:

* storeid
* storename
* city
* citylocation
* page
* pagelimit

## Fetch stores

Just call the `getStore()` method.

Note! You will get first few stores from your account on getStorify.

### Example

```php
$storeResult = $GetStorifyOffersObj->getStore();
```

## Fetch specific store

Pass the `storeid` to fetch a specific store.

### Example

Fetch store having id `gsStore1`.

```php
$storeResult = $GetStorifyOffersObj->getStore(
  $storeid = "gsStore1"
);
```


