
# Bullseye Service Request

Account number and list of devices.

*This model accepts additional fields of type array.*

## Structure

`BullseyeServiceRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `deviceList` | [`DeviceServiceRequest[]`](../../doc/models/device-service-request.md) | Required | A list of devices. | getDeviceList(): array | setDeviceList(array deviceList): void |
| `accountNumber` | [`HplAccountnumber`](../../doc/models/hpl-accountnumber.md) | Required | The numeric ID of the account and must include leading zeroes. This value is indentical to `accountName`. | getAccountNumber(): HplAccountnumber | setAccountNumber(HplAccountnumber accountNumber): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "deviceList": [
    {
      "imei": {
        "imei": "709000000000372",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "BullseyeEnable": {
        "BullseyeEnable": true,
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
  "accountNumber": {
    "accountNumber": "0000123456-00001",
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

