## [Released 2017-01-26](https://github.com/davidtsadler/ebay-sdk-php/releases/tag/8.0.0)

Below are the updates included in this release.

## New Features

### RESTful services now supported.

The SDK now supports eBay's new RESTful services. For the most part you continue to use the SDK in the same way. There are however a few new features available to the SDK that are explained in the [guide](http://devbay.net/sdk/guides/guide/restful-services.html).

```php
<?php
use \DTS\eBaySDK\Constants;
use \DTS\eBaySDK\Browse\Services;
use \DTS\eBaySDK\Browse\Types;
use \DTS\eBaySDK\Browse\Enums;

$service = new Services\BrowseService([
    'authorization' => '<OAUTH TOKEN>',
    'marketplaceId' => Constants\GlobalIds::GB
]);

$request = new Types\SearchForItemsRestRequest();
$request->q = 'Harry Potter';
$request->sort = '-price';
$request->limit = '10';
$request->offset = '0';

$response = $service->searchForItems($request);

if ($response->getStatusCode() === 200) {
    foreach ($response->itemSummaries as $item) {
        printf(
            "(%s) %s: %s %.2f\n",
            $item->itemId,
            $item->title,
            $item->price->currency,
            $item->price->value
        );
    }
}
```

### More services supported.

The SDK now supports all of the following eBay services.

Account, Analytics, Browse, Bulk Data Exchange, Business Policies, Feedback, File Transfer, Finding, Fulfillment, Half Finding, Inventory, Marketing, Merchandising, Merchant Data, Metadata, Order, Post Order, Product, Product Metadata, Related Items Management, Resolution Case Management, Return Management, Shopping, Trading

## Breaking Changes

* Support Shopping API version 983.
* Support Trading API version 983.

### SDK uses HTTPS service endpoints

There where a few services where the SDK was using the HTTP endpoint when making a request. Where possible this has been changed to use the HTTPS endpoint. For most users this change shouldn't cause any problems. However, depending on your system you may find issues with SSL certificate verification. You may be able to resolve this by setting the configuration option [verify](http://devbay.net/sdk/guides/guide/configuration.html#verify) to **false**.