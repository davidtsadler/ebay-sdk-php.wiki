## [Planned release date 2016-06-06](https://github.com/davidtsadler/ebay-sdk-php/milestones/Sophie)

Below are the planned updates that will be included in this release. Note that updates can slip into future releases if they are not completed in time.

## New Features

### [Asynchronous Requests](https://github.com/davidtsadler/ebay-sdk-php/issues/24)

The SDK will support asynchronous requests in your projects. This will be done by implementing an *Async* version of each of the service operations. For example,

```php
// Synchronous request. 
$response = $service->getSingleItem($request);
$item = $result->Item;
print("$item->Title\n");

// Asynchronous request.
$response = $service->getSingleItemAsync($request);
$response->then(function ($result) {
    $item = $result->Item;
    print("$item->Title\n");
  })->otherwise(function ($reason) {
    echo 'Encountered an error: ' . $reason->getMessage();
});
```

## Breaking Changes

### Handler Configuration Option

The [Handler](http://devbay.net/sdk/guides/guide/configuration.html#handler) configuration option will change. In future a handler will be expected to accept a `Psr\Http\Message\RequestInterface` object and return a `GuzzleHttp\Promise\PromiseInterface` object that is fulfilled with a `Psr\Http\Message\ResponseInterface` object or rejected with an exception.

```php
use DTS\eBaySDK\Finding\Services\FindingService;
use GuzzleHttp\Client;

$handler = function (Psr\Http\Message\RequestInterface $request) {
    $client = new Client();

    return $client->sendAsync($request);
};

$service = new FindingService([
    'apiVersion' => '1.13.0',
    'globalId'   => 'EBAY-US',
    'handler'    => $handler
]);
```

These changes are necessary so that the SDK can support asynchronous requests.