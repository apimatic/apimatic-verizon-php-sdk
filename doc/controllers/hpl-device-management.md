# HPL Device Management

```php
$hplDeviceManagementApi = $client->getHplDeviceManagementApi();
```

## Class Name

`HplDeviceManagementApi`


# Add Devices Hyper Precise

Use this API if you want to manage some device settings before you are ready to activate service for the devices.

```php
function addDevicesHyperPrecise(HplAddDevicesRequest $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`HplAddDevicesRequest`](../../doc/models/hpl-add-devices-request.md) | Body, Required | Devices to add to the account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`HplAddDevicesRequest[]`](../../doc/models/hpl-add-devices-request.md).

## Example Usage

```php
$body = HplAddDevicesRequestBuilder::init(
    'preactive',
    [
        HplAccountDeviceListBuilder::init()
            ->deviceIds(
                [
                    HplDeviceIdBuilder::init()
                        ->kind('imei')
                        ->id('709000000000372')
                        ->build(),
                    HplDeviceIdBuilder::init()
                        ->kind('iccid')
                        ->id('80000000000000000009')
                        ->build()
                ]
            )
            ->build(),
        HplAccountDeviceListBuilder::init()
            ->deviceIds(
                [
                    HplDeviceIdBuilder::init()
                        ->kind('imei')
                        ->id('709000000000372')
                        ->build(),
                    HplDeviceIdBuilder::init()
                        ->kind('iccid')
                        ->id('80000000000000000009')
                        ->build()
                ]
            )
            ->build()
    ]
)
    ->customFields(
        [
            HplCustomFieldsBuilder::init()
                ->key('CustomField2')
                ->value('SuperVend')
                ->build()
        ]
    )
    ->groupName('West Region')
    ->numberOfVirtualImei(1)
    ->build();

$hplDeviceManagementApi = $client->getHplDeviceManagementApi();
$apiResponse = $hplDeviceManagementApi->addDevicesHyperPrecise($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'HplAddDevicesRequest[]:';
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
| 400 | Bad Request. | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 401 | Unauthorized | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 403 | Forbidden | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 404 | Not Found / Does not exist | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 405 | Method Not Allowed | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 406 | Format / Request Unacceptable | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 429 | Too many requests | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| 500 | Internal Server Error | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |
| Default | Error response | [`HyperPreciseLocationResultException`](../../doc/models/hyper-precise-location-result-exception.md) |

