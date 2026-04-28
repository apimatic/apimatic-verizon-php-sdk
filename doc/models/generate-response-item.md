
# Generate Response Item

*This model accepts additional fields of type array.*

## Structure

`GenerateResponseItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `imei` | `?string` | Optional | - | getImei(): ?string | setImei(?string imei): void |
| `credential` | [`?GenerateResponseItemCredential`](../../doc/models/generate-response-item-credential.md) | Optional | - | getCredential(): ?GenerateResponseItemCredential | setCredential(?GenerateResponseItemCredential credential): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "imei": "100096454851324",
  "credential": {
    "username": "username6",
    "password": "password0",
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

