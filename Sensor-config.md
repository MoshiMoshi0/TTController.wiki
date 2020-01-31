# Table of contents

* [Format](https://github.com/MoshiMoshi0/TTController/wiki/Sensor-config#Format)
* Variables
  * [Sensors](https://github.com/MoshiMoshi0/TTController/wiki/Sensor-config#Ports)
  * [Offset](https://github.com/MoshiMoshi0/TTController/wiki/Sensor-config#Offset)
  * [CriticalValue](https://github.com/MoshiMoshi0/TTController/wiki/Sensor-config#CriticalValue)
* [Examples](https://github.com/MoshiMoshi0/TTController/wiki/Sensor-config#Examples)

<br>

---

<br>

# Format

```
{
  "Sensors": [<SensorIdentifier>],
  "Config": {
    "Offset": <float?>,
    "CriticalValue": <float?>
  }
}
```

# Variables

## Ports
List of [Sensor identifiers](https://github.com/MoshiMoshi0/TTController/wiki/Sensor-identifier) modified by this config

| Required | Default value | Example 
|----------|---------------|--------
| **Yes** | <pre>[]</pre> | <pre>"Sensors": ["/intelcpu/0/temperature/8"]</pre>

## Offset
Sensor value offset

| Required | Default value | Example 
|----------|---------------|--------
| **No** | | <pre>"Offset": "5"</pre>

## CriticalValue
Critical sensor value<br>If any of the sensors exceed this value all devices will be set to 100% speed

| Required | Default value | Example 
|----------|---------------|--------
| **No** | | <pre>"CriticalValue": "90"</pre>

# Examples
```json
{
  "Sensors": [
    "/intelcpu/0/temperature/8",
    "/intelcpu/0/temperature/0"
  ],
  "Config": {
    "Offset": "-3",
    "CriticalValue": 90
  }
}
```