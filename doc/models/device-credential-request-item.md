
# Device Credential Request Item

*This model accepts additional fields of type array.*

## Structure

`DeviceCredentialRequestItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `imei` | `string` | Required | 15-digit alphanumeric identifier<br><br>**Constraints**: *Pattern*: `^[A-Za-z0-9]{15}$` | getImei(): string | setImei(string imei): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "imei": "221000008775573",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

