
# Hpl Add Devices Request

Request to add the devices.

*This model accepts additional fields of type array.*

## Structure

`HplAddDevicesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `state` | `string` | Required | The initial service state for the devices. The only valid state is "Preactive." | getState(): string | setState(string state): void |
| `devicesToAdd` | [`HplAccountDeviceList[]`](../../doc/models/hpl-account-device-list.md) | Required | The devices that you want to add. | getDevicesToAdd(): array | setDevicesToAdd(array devicesToAdd): void |
| `accountName` | [`?HplAccountname`](../../doc/models/hpl-accountname.md) | Optional | The numeric name of the account and must include leading zeroes. | getAccountName(): ?HplAccountname | setAccountName(?HplAccountname accountName): void |
| `customFields` | [`?(HplCustomFields[])`](../../doc/models/hpl-custom-fields.md) | Optional | The names and values for any custom fields that you want set for the devices as they are added to the account. | getCustomFields(): ?array | setCustomFields(?array customFields): void |
| `groupName` | `?string` | Optional | The name of a device group to add the devices to. They are added to the default device group if you don't include this parameter. | getGroupName(): ?string | setGroupName(?string groupName): void |
| `skuNumber` | `?string` | Optional | The Stock Keeping Unit (SKU) number of a 4G device type with an embedded SIM. | getSkuNumber(): ?string | setSkuNumber(?string skuNumber): void |
| `smsrOid` | `?string` | Optional | **Constraints**: *Minimum Length*: `3`, *Maximum Length*: `32`, *Pattern*: `^[A-Za-z0-9]{3,32}$` | getSmsrOid(): ?string | setSmsrOid(?string smsrOid): void |
| `numberOfVirtualImei` | `?int` | Optional | numberOfVirtualImei. | getNumberOfVirtualImei(): ?int | setNumberOfVirtualImei(?int numberOfVirtualImei): void |
| `uploadType` | `?string` | Optional | uploadType. | getUploadType(): ?string | setUploadType(?string uploadType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "state": "preactive",
  "devicesToAdd": [
    {
      "deviceIds": [
        {
          "kind": "imei",
          "id": "709000000000372",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "kind": "iccid",
          "id": "80000000000000000009",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ]
    },
    {
      "deviceIds": [
        {
          "kind": "imei",
          "id": "709000000000372",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "kind": "iccid",
          "id": "80000000000000000009",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ]
    }
  ],
  "customFields": [
    {
      "key": "CustomField2",
      "value": "SuperVend"
    }
  ],
  "groupName": "West Region",
  "numberOfVirtualImei": 1,
  "accountName": {
    "accountName": "accountName8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "skuNumber": "skuNumber2",
  "smsrOid": "smsrOid6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

