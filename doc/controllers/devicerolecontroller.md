# Devicerolecontroller

```php
$devicerolecontrollerApi = $client->getDevicerolecontrollerApi();
```

## Class Name

`DevicerolecontrollerApi`


# Get ACL Rules by Vendor Id

This API allows the user to get the access control rules defined for them.

```php
function getAclRulesByVendorId(string $vendorId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vendorId` | `string` | Query, Required | The user's Vendor ID<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64`, *Pattern*: `^[a-zA-Z0-9]+$` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeviceRole[]`](../../doc/models/device-role.md).

## Example Usage

```php
$vendorId = 'TestVendor';

$deviceRoleControllerApi = $client->getDeviceRoleControllerApi();
$apiResponse = $deviceRoleControllerApi->getAclRulesByVendorId($vendorId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeviceRole[]:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | `ApiException` |
| 403 | Forbidden | `ApiException` |
| 406 | Not Acceptable | `ApiException` |
| 429 | Too many requests | `ApiException` |
| Default | unexpected error | `ApiException` |

