(Since v1.x)

getOfferItems - This method will fetch all the items of an offer of ACTIVE store of a user.

## Parameters:

* storeid (Mandatory)
* offerid (Mandatory)
* offer_itemid
* offer_itemname
* item_categoryid
* page
* pagelimit

## Fetch items of an offer of a store

Pass `storeid` and `offerid` to fetch items of an offer of a store.

### Example

Fetch items of an offer having id `gsOffer1` of store having id `gsStore1`.

```php
$offerItemsResult = $GetStorifyOffersObj->getOfferItems(
  $storeid = "gsStore1",
  $offerid = "gsOffer1"
);
```

## Fetch specific item of an offer

Pass the `offer_itemid` to fetch specific item of an offer.

### Example

Fetch item having id `gsItem1` of an offer having id `gsOffer1` of the store having id `gsStore1`.

```php
$offerItemsResult = $GetStorifyOffersObj->getOfferItems(
  $storeid = "gsStore1",
  $offerid = "gsOffer1",
  $offer_itemid = "gsItem1"
);
```

## Fetch items by name of an offer

Pass the `offer_itemname` to fetch items by name of an offer.

### Example

Fetch items having name `Protein` of an offer.

```php
$offerItemsResult = $GetStorifyOffersObj->getOfferItems(
  $storeid = "gsStore1",
  $offerid = "gsOffer1",
  $offer_itemid = null,
  $offer_itemname = "Protein"
);
```

## Fetch items by category

Pass `item_categoryid` to fetch items by category id.

### Example

Fetch items that have category id `Foodgrains`.

```php
$offerItemsResult = $GetStorifyOffersObj->getOfferItems(
  $storeid = "gsStore1",
  $offerid = "gsOffer1",
  $offer_itemid = null,
  $offer_itemname = null,
  $item_categoryid = "Foodgrains"
);
```





