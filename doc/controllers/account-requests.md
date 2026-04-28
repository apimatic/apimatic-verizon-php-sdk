# Account Requests

```php
$accountRequestsApi = $client->getAccountRequestsApi();
```

## Class Name

`AccountRequestsApi`


# Get Current Asynchronous Request Status

Returns the current status of an asynchronous request that was made for a single device.

```php
function getCurrentAsynchronousRequestStatus(string $aname, string $requestId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `aname` | `string` | Template, Required | Account name. |
| `requestId` | `string` | Template, Required | UUID from synchronous response. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AsynchronousRequestResult`](../../doc/models/asynchronous-request-result.md).

## Example Usage

```php
$aname = '0252012345-00001';

$requestId = '86c83330-4bf5-4235-9c4e-a83f93aeae4c';

$accountRequestsApi = $client->getAccountRequestsApi();
$apiResponse = $accountRequestsApi->getCurrentAsynchronousRequestStatus(
    $aname,
    $requestId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AsynchronousRequestResult:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    if ($error instanceof ConnectivityManagementResultException) {
        echo 'ConnectivityManagementResultException:', $error;
    }
}
```

## Example Response *(as JSON)*

```json
{
  "requestId": "86c83330-4bf5-4235-9c4e-a83f93aeae4c",
  "status": "Success"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Error response. | [`ConnectivityManagementResultException`](../../doc/models/connectivity-management-result-exception.md) |

