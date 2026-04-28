
# Generate Response Item Credential

*This model accepts additional fields of type array.*

## Structure

`GenerateResponseItemCredential`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `username` | `?string` | Optional | - | getUsername(): ?string | setUsername(?string username): void |
| `password` | `?string` | Optional | - | getPassword(): ?string | setPassword(?string password): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "username": "290sk9vmybmxi1kmx1kxo8w13u",
  "password": "5YW5QBo8unbdIpKApnhR1PhOLPD5",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

