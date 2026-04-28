# Diagnostics Settings

```php
$diagnosticsSettingsApi = $client->getDiagnosticsSettingsApi();
```

## Class Name

`DiagnosticsSettingsApi`


# List Diagnostics Settings

This endpoint retrieves diagnostics settings synchronously.

```php
function listDiagnosticsSettings(string $accountName, string $devices): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountName` | `string` | Query, Required | Account identifier. |
| `devices` | `string` | Query, Required | Devices list formatted as "id, kind" |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DiagnosticObservationSetting[]`](../../doc/models/diagnostic-observation-setting.md).

## Example Usage

```php
$accountName = '0000123456-00001';

$devices = '864508030026238,IMEI';

$diagnosticsSettingsApi = $client->getDiagnosticsSettingsApi();
$apiResponse = $diagnosticsSettingsApi->listDiagnosticsSettings(
    $accountName,
    $devices
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DiagnosticObservationSetting[]:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    if ($error instanceof DeviceDiagnosticsResultException) {
        echo 'DeviceDiagnosticsResultException:', $error;
    }
}
```

## Example Response *(as JSON)*

```json
[
  {
    "accountName": "string",
    "device": {
      "id": "864508030026238",
      "kind": "IMEI"
    },
    "attributes": [
      {
        "name": "MANUFACTURER",
        "value": "string",
        "createdOn": "2019-09-07T23:08:03.532Z",
        "isObservable": true,
        "isObserving": true,
        "frequency": {
          "value": 5,
          "unit": "SECOND"
        }
      }
    ]
  }
]
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response. | [`DeviceDiagnosticsResultException`](../../doc/models/device-diagnostics-result-exception.md) |

