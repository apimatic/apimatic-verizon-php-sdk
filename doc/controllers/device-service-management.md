# Device Service Management

```php
$deviceServiceManagementApi = $client->getDeviceServiceManagementApi();
```

## Class Name

`DeviceServiceManagementApi`

## Methods

* [Get Device Hyper Precise Status](../../doc/controllers/device-service-management.md#get-device-hyper-precise-status)
* [Update Device Hyper Precise Status](../../doc/controllers/device-service-management.md#update-device-hyper-precise-status)


# Get Device Hyper Precise Status

Gets the list of a status for hyper-precise location devices.

```php
function getDeviceHyperPreciseStatus(HplImei $imei, HplAccountnumber $accountNumber): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `imei` | [`HplImei`](../../doc/models/hpl-imei.md) | Query, Required | The International Mobile Equipment Identifier of the device. |
| `accountNumber` | [`HplAccountnumber`](../../doc/models/hpl-accountnumber.md) | Query, Required | The numeric name of the account and must include leading zeroes. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BullseyeServiceResult`](../../doc/models/bullseye-service-result.md).

## Example Usage

```php
$imei = HplImeiBuilder::init()
    ->imei('709000000000372')
    ->build();

$accountNumber = HplAccountnumberBuilder::init()
    ->accountNumber('0000123456-00001')
    ->build();

$deviceServiceManagementApi = $client->getDeviceServiceManagementApi();
$apiResponse = $deviceServiceManagementApi->getDeviceHyperPreciseStatus(
    $imei,
    $accountNumber
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BullseyeServiceResult:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    if ($error instanceof HyperPreciseLocationResultException) {
        echo 'HyperPreciseLocationResultException:', $error;
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 401 | Unauthorized request. Access token is missing or invalid. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 403 | Forbidden request. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 404 | Bad request. Not found. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 409 | Bad request. Conflict state. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 500 | Internal Server Error. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |


# Update Device Hyper Precise Status

Enable/disable hyper-precise service for a device.

```php
function updateDeviceHyperPreciseStatus(BullseyeServiceRequest $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BullseyeServiceRequest`](../../doc/models/bullseye-service-request.md) | Body, Required | List of devices and hyper-precise required statuses. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BullseyeServiceResult`](../../doc/models/bullseye-service-result.md).

## Example Usage

```php
$body = BullseyeServiceRequestBuilder::init(
    [
        DeviceServiceRequestBuilder::init(
            HplImeiBuilder::init()
                ->imei('709000000000372')
                ->build(),
            HplBullseyeEnableBuilder::init()
                ->bullseyeEnable(true)
                ->build()
        )->build()
    ],
    HplAccountnumberBuilder::init()
        ->accountNumber('0000123456-00001')
        ->build()
)->build();

$deviceServiceManagementApi = $client->getDeviceServiceManagementApi();
$apiResponse = $deviceServiceManagementApi->updateDeviceHyperPreciseStatus($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BullseyeServiceResult:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    if ($error instanceof HyperPreciseLocationResultException) {
        echo 'HyperPreciseLocationResultException:', $error;
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 401 | Unauthorized request. Access token is missing or invalid. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 403 | Forbidden request. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 404 | Bad request. Not found. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 409 | Bad request. Conflict state. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 500 | Internal Server Error. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |

