
# Aggregate Session Report Request

Request for getting an aggregated session report.

*This model accepts additional fields of type array.*

## Structure

`AggregateSessionReportRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountNumber` | [`HplAccountnumber`](../../doc/models/hpl-accountnumber.md) | Required | The numeric ID of the account and must include leading zeroes. This value is indentical to `accountName`. | getAccountNumber(): HplAccountnumber | setAccountNumber(HplAccountnumber accountNumber): void |
| `startDate` | `?string` | Optional | Start date of session to include. If not specified  information will be shown from the earliest available (180 days). Can be either date in ISO 8601 format or predefined constants. | getStartDate(): ?string | setStartDate(?string startDate): void |
| `endDate` | `?string` | Optional | End date of session to include. If not specified  information will be shown to the latest available. Can be either date in ISO 8601 format or predefined constants. | getEndDate(): ?string | setEndDate(?string endDate): void |
| `imei` | `string[]` | Required | Devices for which return usage info. Could be 0, 1 or more. In case of 0 will return all devices belonging to customer (except of filtered by other parameters). | getImei(): array | setImei(array imei): void |
| `deviceGroup` | `?string` | Optional | User defined group name the devices are a member of. | getDeviceGroup(): ?string | setDeviceGroup(?string deviceGroup): void |
| `deviceLabel` | `?string` | Optional | Optional filter parameter. | getDeviceLabel(): ?string | setDeviceLabel(?string deviceLabel): void |
| `dataPlan` | `?string` | Optional | The data plan the devices beign queried belong to. | getDataPlan(): ?string | setDataPlan(?string dataPlan): void |
| `noSessionFlag` | `?string` | Optional | Optional filter parameter which return only devices with no sessions. | getNoSessionFlag(): ?string | setNoSessionFlag(?string noSessionFlag): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "accountNumber": {
    "accountNumber": "0000123456-00001",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "startDate": "12/09/2022 22:01:06",
  "endDate": "12/09/2022 22:01:08",
  "imei": [
    "709000000000372"
  ],
  "noSessionFlag": "false",
  "deviceGroup": "deviceGroup4",
  "deviceLabel": "deviceLabel4",
  "dataPlan": "dataPlan2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

