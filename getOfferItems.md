(Since v1.x)

getOfferItems - This method will fetch all the items of an offer of ACTIVE store of a user.

## Parameters:

* storeid (Mandatory)
* offerid (Mandatory)
* offer_itemid
* offer_item_name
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

## Fetch specific item of the offer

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
