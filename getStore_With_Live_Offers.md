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

## Fetch LIVE offers from a specific store

Pass the `storeid` to fetch LIVE offers from a specific store.

### Example

Fetch LIVE offers of a store having id `gsStore1`.

```php
$liveOffersResult = $GetStorifyOffersObj->getStore_With_Live_Offers(
  $storeid = "gsStore1"
);
```

## Fetch LIVE offers by store name

Pass the `storename` to fetch LIVE offers by store name.

### Example

Fetch LIVE offers by store name `Grocery`.

```php
$liveOffersResult = $GetStorifyOffersObj->getStore_With_Live_Offers(
  $storeid = null,
  $storename = "Grocery"
);
```

## Fetch LIVE offers by store city

Pass the `city` to fetch LIVE offers by store city.

### Example

Fetch LIVE offers of stores in city `Bangalore`.

```php
$liveOffersResult = $GetStorifyOffersObj->getStore_With_Live_Offers(
  $storeid = null,
  $storename = null,
  $city = "Bangalore"
);
```

## Fetch LIVE offers by store city location

Pass the `citylocation` to fetch LIVE offers by city location of stores.

### Example

Fetch LIVE offers of stores in city location `Indiranagar`.

```php
$liveOffersResult = $GetStorifyOffersObj->getStore_With_Live_Offers(
  $storeid = null,
  $storename = null,
  $city = null,
  $citylocation = "Indiranagar"
);
```





