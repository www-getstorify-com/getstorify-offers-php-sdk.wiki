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

## Fetch stores by name

Pass the `storename` to fetch stores by name.

### Example

Fetch stores having name `Grocery`.

```php
$storeResult = $GetStorifyOffersObj->getStore(
  $storeid = null,
  $storename = "Grocery"
);
```

## Fetch stores by city

Pass the `city` to fetch stores by city.

### Example

Fetch stores in city `Bangalore`.

```php
$storeResult = $GetStorifyOffersObj->getStore(
  $storeid = null,
  $storename = null,
  $city = "Bangalore"
);
```

## Fetch stores by city location

Pass the `citylocation` to fetch stores by city.

### Example

Fetch stores in city location `Indiranagar`.

```php
$storeResult = $GetStorifyOffersObj->getStore(
  $storeid = null,
  $storename = null,
  $city = null,
  $citylocation = "Indiranagar"
);
```


