
# Aggregate Usage Item

Contains usage information per device.

*This model accepts additional fields of type array.*

## Structure

`AggregateUsageItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `imei` | [`?HplImei`](../../doc/models/hpl-imei.md) | Optional | The International Mobile Equipment Identifier of the device. | getImei(): ?HplImei | setImei(?HplImei imei): void |
| `numberOfSessions` | `?int` | Optional | Number of sessions established by the device reporting usage. | getNumberOfSessions(): ?int | setNumberOfSessions(?int numberOfSessions): void |
| `bytesTransferred` | `?int` | Optional | The amount of data transferred by the device reporting usage, measured in Bytes. | getBytesTransferred(): ?int | setBytesTransferred(?int bytesTransferred): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "numberOfSessions": 1,
  "bytesTransferred": 2057,
  "imei": {
    "imei": "imei0",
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

