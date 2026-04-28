
# Bullseye Service Result

Status of Hyper Precise Location on the device.

*This model accepts additional fields of type array.*

## Structure

`BullseyeServiceResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountNumber` | [`?HplAccountnumber`](../../doc/models/hpl-accountnumber.md) | Optional | The numeric ID of the account and must include leading zeroes. This value is indentical to `accountName`. | getAccountNumber(): ?HplAccountnumber | setAccountNumber(?HplAccountnumber accountNumber): void |
| `deviceList` | [`?(DeviceServiceInformation[])`](../../doc/models/device-service-information.md) | Optional | List of devices. | getDeviceList(): ?array | setDeviceList(?array deviceList): void |
| `responseType` | [`?ApiResponseCode`](../../doc/models/api-response-code.md) | Optional | ResponseCode and/or a message indicating success or failure of the request. | getResponseType(): ?ApiResponseCode | setResponseType(?ApiResponseCode responseType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "accountNumber": {
    "accountNumber": "accountNumber0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "deviceList": [
    {
      "responseType": {
        "responseCode": "INTERNAL_ERROR",
        "message": "message8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "imei": {
        "imei": "imei0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "BullseyeEnable": {
        "BullseyeEnable": false,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "responseType": {
    "responseCode": "INTERNAL_ERROR",
    "message": "message8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

