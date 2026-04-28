# Sensor Insights Smart Alert Metrics

```php
$sensorInsightsSmartAlertMetricsApi = $client->getSensorInsightsSmartAlertMetricsApi();
```

## Class Name

`SensorInsightsSmartAlertMetricsApi`


# Sensorinsightsmetricsquery

Get Device Alerts for the most recent daily period, up to 30 days.

```php
function sensorinsightsmetricsquery(DtoQueryMetrics $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DtoQueryMetrics`](../../doc/models/dto-query-metrics.md) | Body, Required | Daily period requested, up to 30 days. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DtoQueryMetricsResponse`](../../doc/models/dto-query-metrics-response.md).

## Example Usage

```php
$body = DtoQueryMetricsBuilder::init()
    ->days(30)
    ->build();

$sensorInsightsSmartAlertMetricsApi = $client->getSensorInsightsSmartAlertMetricsApi();
$apiResponse = $sensorInsightsSmartAlertMetricsApi->sensorinsightsmetricsquery($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DtoQueryMetricsResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    if ($error instanceof M400ManagementErrorException) {
        echo 'M400ManagementErrorException:', $error;
    } elseif ($error instanceof ManagementErrorException) {
        echo 'ManagementErrorException:', $error;
    } elseif ($error instanceof M403ManagementErrorException) {
        echo 'M403ManagementErrorException:', $error;
    } elseif ($error instanceof M500ManagementErrorException) {
        echo 'M500ManagementErrorException:', $error;
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`M400ManagementErrorException`](../../doc/models/m400-management-error-exception.md) |
| 401 | UnAuthorized | [`ManagementErrorException`](../../doc/models/management-error-exception.md) |
| 403 | Forbidden | [`M403ManagementErrorException`](../../doc/models/m403-management-error-exception.md) |
| 500 | Internal server error. | [`M500ManagementErrorException`](../../doc/models/m500-management-error-exception.md) |

