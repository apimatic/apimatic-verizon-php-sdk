
# Hpl Custom Fields

User assigned custom fields to use for fitering

## Structure

`HplCustomFields`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `key` | `?string` | Optional | key property<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `32` | getKey(): ?string | setKey(?string key): void |
| `value` | `?string` | Optional | value of the key property<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `32` | getValue(): ?string | setValue(?string value): void |

## Example (as JSON)

```json
{
  "key": "key4",
  "value": "value6"
}
```

