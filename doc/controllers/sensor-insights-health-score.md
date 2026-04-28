# Sensor Insights Health Score

```php
$sensorInsightsHealthScoreApi = $client->getSensorInsightsHealthScoreApi();
```

## Class Name

`SensorInsightsHealthScoreApi`

## Methods

* [Sensor Insights Health Score Summary](../../doc/controllers/sensor-insights-health-score.md#sensor-insights-health-score-summary)
* [Sensor Insights Get Network Health Score Response](../../doc/controllers/sensor-insights-health-score.md#sensor-insights-get-network-health-score-response)


# Sensor Insights Health Score Summary

```php
function sensorInsightsHealthScoreSummary(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DtoHealthScoreSummary`](../../doc/models/dto-health-score-summary.md).

## Example Usage

```php
$sensorInsightsHealthScoreApi = $client->getSensorInsightsHealthScoreApi();
$apiResponse = $sensorInsightsHealthScoreApi->sensorInsightsHealthScoreSummary();

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DtoHealthScoreSummary:';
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
| 406 | Not Acceptable | [`ManagementErrorException`](../../doc/models/management-error-exception.md) |
| 415 | Unsupported media type | [`ManagementErrorException`](../../doc/models/management-error-exception.md) |
| 429 | Too many requests | [`ManagementErrorException`](../../doc/models/management-error-exception.md) |
| 500 | Internal server error. | [`M500ManagementErrorException`](../../doc/models/m500-management-error-exception.md) |
| Default | Unexpected error | [`ManagementErrorException`](../../doc/models/management-error-exception.md) |


# Sensor Insights Get Network Health Score Response

```php
function sensorInsightsGetNetworkHealthScoreResponse(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DtoGetNetworkHealthScoreResponse`](../../doc/models/dto-get-network-health-score-response.md).

## Example Usage

```php
$sensorInsightsHealthScoreApi = $client->getSensorInsightsHealthScoreApi();
$apiResponse = $sensorInsightsHealthScoreApi->sensorInsightsGetNetworkHealthScoreResponse();

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DtoGetNetworkHealthScoreResponse:';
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
| 406 | Not Acceptable | [`ManagementErrorException`](../../doc/models/management-error-exception.md) |
| 415 | Unsupported media type | [`ManagementErrorException`](../../doc/models/management-error-exception.md) |
| 429 | Too many requests | [`ManagementErrorException`](../../doc/models/management-error-exception.md) |
| 500 | Internal server error. | [`M500ManagementErrorException`](../../doc/models/m500-management-error-exception.md) |
| Default | Unexpected error | [`ManagementErrorException`](../../doc/models/management-error-exception.md) |

