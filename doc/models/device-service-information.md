
# Device Service Information

Device service information.

*This model accepts additional fields of type array.*

## Structure

`DeviceServiceInformation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `responseType` | [`?ApiResponseCode`](../../doc/models/api-response-code.md) | Optional | ResponseCode and/or a message indicating success or failure of the request. | getResponseType(): ?ApiResponseCode | setResponseType(?ApiResponseCode responseType): void |
| `imei` | [`HplImei`](../../doc/models/hpl-imei.md) | Required | The International Mobile Equipment Identifier of the device. | getImei(): HplImei | setImei(HplImei imei): void |
| `bullseyeEnable` | [`HplBullseyeEnable`](../../doc/models/hpl-bullseye-enable.md) | Required | A flag that shows if Hyper Precise is enabled (true) or disabled (false). | getBullseyeEnable(): HplBullseyeEnable | setBullseyeEnable(HplBullseyeEnable bullseyeEnable): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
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

