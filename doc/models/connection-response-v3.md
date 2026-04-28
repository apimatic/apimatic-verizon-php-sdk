
# Connection Response V3

response for api/v3/clients/connection

## Structure

`ConnectionResponseV3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `mqttUrLs` | `string[]` | Required | **Constraints**: *Minimum Items*: `1`, *Maximum Items*: `20`, *Maximum Length*: `1024`, *Pattern*: `^(http?mqtt)://[^\s/$.?#].[^\s]*$` | getMqttUrLs(): array | setMqttUrLs(array mqttUrLs): void |

## Example (as JSON)

```json
{
  "MqttURLs": [
    "MqttURLs4",
    "MqttURLs5",
    "MqttURLs6"
  ]
}
```

