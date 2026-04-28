
# Credentials Request

*This model accepts additional fields of type array.*

## Structure

`CredentialsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ecpd` | `string` | Required | Enterprise Customer Profile ID | getEcpd(): string | setEcpd(string ecpd): void |
| `accountNumber` | `string` | Required | Billing Account Number | getAccountNumber(): string | setAccountNumber(string accountNumber): void |
| `items` | [`DeviceCredentialRequestItem[]`](../../doc/models/device-credential-request-item.md) | Required | List of devices (1-50 items)<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `50` | getItems(): array | setItems(array items): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ECPD": "3161585",
  "accountNumber": "0844021539-00001",
  "items": [
    {
      "imei": "221000008775573",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

