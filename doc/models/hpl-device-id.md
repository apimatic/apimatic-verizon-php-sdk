
# Hpl Device Id

Identifier object pairs of kind/id

*This model accepts additional fields of type array.*

## Structure

`HplDeviceId`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `kind` | `?string` | Optional | The type of ID. This can be IMEI or ICCID. | getKind(): ?string | setKind(?string kind): void |
| `id` | `?string` | Optional | The ID value. | getId(): ?string | setId(?string id): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "kind": "kind4",
  "id": "id6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

