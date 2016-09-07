## [Released 2016-09-03](https://github.com/davidtsadler/ebay-sdk-php/releases/tag/7.0.0)

Below are the updates included in this release.

## New Features

### [JMESPath Expressions in the SDK](http://devbay.net/sdk/guides/guide/jmespath.html)

[JMESPath](http://jmespath.org/) allows you to declaratively specify how to extract elements from a JSON document. The eBay SDK for PHP now allows you to use JMESPath expressions to declaratively extract data from an API response. The SDK provides a ``search`` method where a JMESPath expression can be passed to extract data from a response object. Using an expression to query the data can reduce the amount of code in your projects and concisely express the data you are extracting.

```php
//  How the request is filled in is not shown.
$request = new Types\FindItemsAdvancedRequest();

$response = $service->findItemsAdvanced($request);

// Work with just the searchResult from the response.
$searchResult = $response->searchResult;
```

First, we show how to obtain an array of the item Ids by iterating through the items.

```php
$result  = [];
foreach ($searchResult->item as $item) {
    $result[] = $item->itemId;
}
```
Using a JMESPath expression the same example can re-written as:

```php
$result = $searchResult->search('item[].itemId');
```

A `var_dump($result)` for both examples produce the following::

```php
Array
(
    [0] => 282108587906
    [1] => 272319687567
    [2] => 302020618673
    [3] => 162150617662
)
```
More information can be found in the [guide](http://devbay.net/sdk/guides/guide/jmespath.html).

### Properties on DecimalType can now be integer or double values.

The [DecimalType](https://github.com/davidtsadler/ebay-sdk-php/blob/master/src/Types/DecimalType.php) will now allow integer or double values to be assigned to it's properties. This is because the [decimal type](http://developer.ebay.com/DevZone/XML/docs/Reference/eBay/types/simpleTypes.html#decimal) used in the XML can contain the digits 0-9, a hyphen to designate negative numbers as needed, and a period (".") for the decimal separator.

```php
$decimal = new  DTS\eBaySDK\Types\DecimalType();

// Assign integer values.
$decimal->value = 123;
$decimal->value = -123;

// Assign double values.
$decimal->value = 1.23;
$decimal->value = -1.23;
```

## Breaking Changes

* Support Merchant Data API version 981.
* Support Shopping API version 981.
* Support Trading API version 981.
