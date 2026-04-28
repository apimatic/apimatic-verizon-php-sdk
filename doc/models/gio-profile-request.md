
# Gio Profile Request

## Structure

`GioProfileRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `devices` | [`GioDeviceList[]`](../../doc/models/gio-device-list.md) | Required | **Constraints**: *Maximum Items*: `100` | getDevices(): array | setDevices(array devices): void |
| `accountName` | `string` | Required | **Constraints**: *Minimum Length*: `3`, *Maximum Length*: `32`, *Pattern*: `^[0-9\-]{3,32}$` | getAccountName(): string | setAccountName(string accountName): void |
| `smrsOid` | `?string` | Optional | The Subscription Manager Secure Router Object ID, used for remote SIM provisioning. SMSR securely routes the download and management of eSIM profiles. | getSmrsOid(): ?string | setSmrsOid(?string smrsOid): void |
| `mdnZipCode` | `?string` | Optional | **Constraints**: *Minimum Length*: `5`, *Maximum Length*: `5`, *Pattern*: `^[0-9]{5,5}$` | getMdnZipCode(): ?string | setMdnZipCode(?string mdnZipCode): void |
| `servicePlan` | `?string` | Optional | **Constraints**: *Minimum Length*: `3`, *Maximum Length*: `32`, *Pattern*: `^[A-Za-z0-9 ]{3,32}$` | getServicePlan(): ?string | setServicePlan(?string servicePlan): void |

## Example (as JSON)

```json
{
  "devices": [
    {
      "deviceIds": [
        {
          "kind": "kind8",
          "id": "id0"
        }
      ]
    }
  ],
  "accountName": "0000123456-00001",
  "smrsOid": "1.3.6.1.4.1.#####.1.500.200.101.5",
  "mdnZipCode": "12345",
  "servicePlan": "service plan name"
}
```

