# Device Credential Management

```php
$deviceCredentialManagementApi = $client->getDeviceCredentialManagementApi();
```

## Class Name

`DeviceCredentialManagementApi`

## Methods

* [Retrieve Credentials](../../doc/controllers/device-credential-management.md#retrieve-credentials)
* [Generate Credentials](../../doc/controllers/device-credential-management.md#generate-credentials)
* [Reset Credentials](../../doc/controllers/device-credential-management.md#reset-credentials)
* [Drop Credentials](../../doc/controllers/device-credential-management.md#drop-credentials)


# Retrieve Credentials

```php
function retrieveCredentials(CredentialsRequest $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CredentialsRequest`](../../doc/models/credentials-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`RetrieveResponse`](../../doc/models/retrieve-response.md).

## Example Usage

```php
$body = CredentialsRequestBuilder::init(
    '3161585',
    '0844021539-00001',
    [
        DeviceCredentialRequestItemBuilder::init(
            '221000008775573'
        )->build()
    ]
)->build();

$deviceCredentialManagementApi = $client->getDeviceCredentialManagementApi();
$apiResponse = $deviceCredentialManagementApi->retrieveCredentials($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'RetrieveResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    if ($error instanceof ErrorResponseException) {
        echo 'ErrorResponseException:', $error;
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request / Verification Failure | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized | `ApiException` |


# Generate Credentials

```php
function generateCredentials(CredentialsRequest $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CredentialsRequest`](../../doc/models/credentials-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GenerateResponse`](../../doc/models/generate-response.md).

## Example Usage

```php
$body = CredentialsRequestBuilder::init(
    '3161585',
    '0844021539-00001',
    [
        DeviceCredentialRequestItemBuilder::init(
            '221000008775573'
        )->build()
    ]
)->build();

$deviceCredentialManagementApi = $client->getDeviceCredentialManagementApi();
$apiResponse = $deviceCredentialManagementApi->generateCredentials($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GenerateResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    if ($error instanceof ErrorResponseException) {
        echo 'ErrorResponseException:', $error;
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Reset Credentials

```php
function resetCredentials(CredentialsRequest $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CredentialsRequest`](../../doc/models/credentials-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GenerateResponse`](../../doc/models/generate-response.md).

## Example Usage

```php
$body = CredentialsRequestBuilder::init(
    '3161585',
    '0844021539-00001',
    [
        DeviceCredentialRequestItemBuilder::init(
            '221000008775573'
        )->build()
    ]
)->build();

$deviceCredentialManagementApi = $client->getDeviceCredentialManagementApi();
$apiResponse = $deviceCredentialManagementApi->resetCredentials($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GenerateResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    if ($error instanceof ErrorResponseException) {
        echo 'ErrorResponseException:', $error;
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Drop Credentials

```php
function dropCredentials(CredentialsRequest $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CredentialsRequest`](../../doc/models/credentials-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DropResponse`](../../doc/models/drop-response.md).

## Example Usage

```php
$body = CredentialsRequestBuilder::init(
    '3161585',
    '0844021539-00001',
    [
        DeviceCredentialRequestItemBuilder::init(
            '221000008775573'
        )->build()
    ]
)->build();

$deviceCredentialManagementApi = $client->getDeviceCredentialManagementApi();
$apiResponse = $deviceCredentialManagementApi->dropCredentials($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DropResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    if ($error instanceof ErrorResponseException) {
        echo 'ErrorResponseException:', $error;
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

