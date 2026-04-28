
# Getting Started with Verizon

## Introduction

The Verizon Edge Discovery Service API can direct your application clients to connect to the optimal service endpoints for your Multi-access Edge Computing (MEC) applications for every session. The Edge Discovery Service takes into account the current location of a device, its IP anchor location, current network traffic and other factors to determine which 5G Edge platform a device should connect to.

Verizon Terms of Service: [https://www.verizon.com/business/5g-edge-portal/legal.html](https://www.verizon.com/business/5g-edge-portal/legal.html)

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "sdksio/apimatic-verizon-sdk:1.0.0"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "sdksio/apimatic-verizon-sdk": "1.0.0"
}
```

You can also view the package at:
https://packagist.org/packages/sdksio/apimatic-verizon-sdk#1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| thingspaceOauthCredentials | [`ThingspaceOauthCredentials`](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/auth/oauth-2-client-credentials-grant.md) | The Credentials Setter for OAuth 2 Client Credentials Grant |
| vzM2MTokenCredentials | [`VzM2MTokenCredentials`](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| sessionTokenCredentials | [`SessionTokenCredentials`](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/auth/custom-header-signature-1.md) | The Credentials Setter for Custom Header Signature |
| thingspaceOauth1Credentials | [`ThingspaceOauth1Credentials`](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/auth/oauth-2-client-credentials-grant-1.md) | The Credentials Setter for OAuth 2 Client Credentials Grant |

The API client can be initialized as follows:

```php
use VerizonLib\Logging\LoggingConfigurationBuilder;
use VerizonLib\Logging\RequestLoggingConfigurationBuilder;
use VerizonLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use VerizonLib\Environment;
use VerizonLib\Authentication\ThingspaceOauthCredentialsBuilder;
use VerizonLib\Models\OauthScopeThingspaceOauth;
use VerizonLib\Authentication\VzM2MTokenCredentialsBuilder;
use VerizonLib\Authentication\SessionTokenCredentialsBuilder;
use VerizonLib\Authentication\ThingspaceOauth1CredentialsBuilder;
use VerizonLib\VerizonClientBuilder;

$client = VerizonClientBuilder::init()
    ->thingspaceOauthCredentials(
        ThingspaceOauthCredentialsBuilder::init(
            'OAuthClientId',
            'OAuthClientSecret'
        )
            ->oauthScopes(
                [
                    OauthScopeThingspaceOauth::DISCOVERYREAD,
                    OauthScopeThingspaceOauth::SERVICEPROFILEREAD
                ]
            )
    )
    ->vzM2MTokenCredentials(
        VzM2MTokenCredentialsBuilder::init(
            'VZ-M2M-Token'
        )
    )
    ->sessionTokenCredentials(
        SessionTokenCredentialsBuilder::init(
            'SessionToken'
        )
    )
    ->thingspaceOauth1Credentials(
        ThingspaceOauth1CredentialsBuilder::init(
            'OAuthClientId',
            'OAuthClientSecret'
        )
    )
    ->environment(Environment::PRODUCTION)
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |
| STAGING | - |
| DEV | - |
| QA | - |
| MOCK_SERVER_FOR_LIMITED_AVAILABILITY_SEE_QUICK_START | - |

## Authorization

This API uses the following authentication schemes.

* [`thingspace_oauth (OAuth 2 Client Credentials Grant)`](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/auth/oauth-2-client-credentials-grant.md)
* [`VZ-M2M-Token (Custom Header Signature)`](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/auth/custom-header-signature.md)
* [`SessionToken (Custom Header Signature)`](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/auth/custom-header-signature-1.md)
* [`thingspace_oauth1 (OAuth 2 Client Credentials Grant)`](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/auth/oauth-2-client-credentials-grant-1.md)

## List of APIs

* [5G Edge Platforms](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/5g-edge-platforms.md)
* [Service Endpoints](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/service-endpoints.md)
* [Service Profiles](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/service-profiles.md)
* [Device Management](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/device-management.md)
* [Device Groups](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/device-groups.md)
* [Session Management](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/session-management.md)
* [Connectivity Callbacks](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/connectivity-callbacks.md)
* [Account Requests](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/account-requests.md)
* [Service Plans](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/service-plans.md)
* [Device Diagnostics](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/device-diagnostics.md)
* [Device Monitoring](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/device-monitoring.md)
* [Device Profile Management](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/device-profile-management.md)
* [E UICC Device Profile Management](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/e-uicc-device-profile-management.md)
* [Devices Locations](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/devices-locations.md)
* [Devices Location Subscriptions](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/devices-location-subscriptions.md)
* [Device Location Callbacks](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/device-location-callbacks.md)
* [Usage Trigger Management](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/usage-trigger-management.md)
* [Software Management Subscriptions V1](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-subscriptions-v1.md)
* [Software Management Licenses V1](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-licenses-v1.md)
* [Firmware V1](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/firmware-v1.md)
* [Software Management Callbacks V1](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-callbacks-v1.md)
* [Software Management Reports V1](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-reports-v1.md)
* [Software Management Subscriptions V2](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-subscriptions-v2.md)
* [Software Management Licenses V2](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-licenses-v2.md)
* [Campaigns V2](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/campaigns-v2.md)
* [Software Management Callbacks V2](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-callbacks-v2.md)
* [Software Management Reports V2](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-reports-v2.md)
* [Client Logging](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/client-logging.md)
* [Server Logging](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/server-logging.md)
* [Configuration Files](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/configuration-files.md)
* [Software Management Subscriptions V3](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-subscriptions-v3.md)
* [Software Management Licenses V3](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-licenses-v3.md)
* [Campaigns V3](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/campaigns-v3.md)
* [Software Management Reports V3](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-reports-v3.md)
* [Firmware V3](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/firmware-v3.md)
* [Account Devices](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/account-devices.md)
* [Software Management Callbacks V3](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/software-management-callbacks-v3.md)
* [SIM Securefor Io T Licenses](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sim-securefor-io-t-licenses.md)
* [Account Subscriptions](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/account-subscriptions.md)
* [Performance Metrics](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/performance-metrics.md)
* [Diagnostics Subscriptions](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/diagnostics-subscriptions.md)
* [Diagnostics Observations](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/diagnostics-observations.md)
* [Diagnostics History](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/diagnostics-history.md)
* [Diagnostics Settings](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/diagnostics-settings.md)
* [Diagnostics Callbacks](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/diagnostics-callbacks.md)
* [Diagnostics Factory Reset](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/diagnostics-factory-reset.md)
* [Cloud Connector Subscriptions](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/cloud-connector-subscriptions.md)
* [Cloud Connector Devices](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/cloud-connector-devices.md)
* [HPL Device Management](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/hpl-device-management.md)
* [Device Service Management](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/device-service-management.md)
* [Device Reports](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/device-reports.md)
* [Hyper Precise Location Callbacks](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/hyper-precise-location-callbacks.md)
* [Device Credential Management](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/device-credential-management.md)
* [Anomaly Settings](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/anomaly-settings.md)
* [Anomaly Triggers](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/anomaly-triggers.md)
* [Anomaly Triggers V2](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/anomaly-triggers-v2.md)
* [Wireless Network Performance](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/wireless-network-performance.md)
* [Managinge SIM Profiles](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/managinge-sim-profiles.md)
* [Device SMS Messaging](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/device-sms-messaging.md)
* [Device Actions](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/device-actions.md)
* [Thing Space Qualityof Service API Actions](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/thing-space-qualityof-service-api-actions.md)
* [Promotion Period Information](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/promotion-period-information.md)
* [Retrievethe Triggers](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/retrievethe-triggers.md)
* [Update Triggers](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/update-triggers.md)
* [SIM Actions](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sim-actions.md)
* [Global Reporting](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/global-reporting.md)
* [Devicerolecontroller](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/devicerolecontroller.md)
* [App Config Service](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/app-config-service.md)
* [Map Data Manager](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/map-data-manager.md)
* [Retrieve Rate Plan List](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/retrieve-rate-plan-list.md)
* [Create Price Plan Triggers](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/create-price-plan-triggers.md)
* [Update Price Plan Triggers](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/update-price-plan-triggers.md)
* [5G BI Device Actions](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/5g-bi-device-actions.md)
* [Sensor Insights Sensors](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sensor-insights-sensors.md)
* [Sensor Insights Devices](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sensor-insights-devices.md)
* [Sensor Insights Gateways](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sensor-insights-gateways.md)
* [Sensor Insights Smart Alerts](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sensor-insights-smart-alerts.md)
* [Sensor Insights Rules](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sensor-insights-rules.md)
* [Sensor Insights Health Score](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sensor-insights-health-score.md)
* [Sensor Insights Notification Groups](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sensor-insights-notification-groups.md)
* [Sensor Insights Users](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sensor-insights-users.md)
* [Sensor Insights Device Profile](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sensor-insights-device-profile.md)
* [Sensor Insights Smart Alert Metrics](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sensor-insights-smart-alert-metrics.md)
* [Accounts](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/accounts.md)
* [SMS](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/sms.md)
* [Exclusions](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/exclusions.md)
* [Billing](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/billing.md)
* [Targets](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/targets.md)
* [PWN](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/pwn.md)
* [Registration](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/controllers/registration.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [FileWrapper](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/file-wrapper.md)
* [ApiResponse](https://www.github.com/apimatic/apimatic-verizon-php-sdk/tree/1.0.0/doc/api-response.md)

