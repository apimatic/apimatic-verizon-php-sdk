
# Device Service Request

Device information.

*This model accepts additional fields of type array.*

## Structure

`DeviceServiceRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

