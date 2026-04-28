
# Hpl Bullseye Enable

A flag that shows if Hyper Precise is enabled (true) or disabled (false).

*This model accepts additional fields of type array.*

## Structure

`HplBullseyeEnable`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `bullseyeEnable` | `?bool` | Optional | - | getBullseyeEnable(): ?bool | setBullseyeEnable(?bool bullseyeEnable): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "BullseyeEnable": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

