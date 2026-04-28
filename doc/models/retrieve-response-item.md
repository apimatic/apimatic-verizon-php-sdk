
# Retrieve Response Item

*This model accepts additional fields of type array.*

## Structure

`RetrieveResponseItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `imei` | `?string` | Optional | - | getImei(): ?string | setImei(?string imei): void |
| `username` | `?string` | Optional | Present if credentials exist | getUsername(): ?string | setUsername(?string username): void |
| `failure` | `?string` | Optional | Present if retrieval failed | getFailure(): ?string | setFailure(?string failure): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "imei": "100096454851324",
  "username": "290sk9vmybmxi1kmx1kxo8w13u",
  "failure": "No active username",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

