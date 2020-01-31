# Table of contents

* [Format](https://github.com/MoshiMoshi0/TTController/wiki/ComputerStateProfile-config#Format)
* Variables
  * [StateType](https://github.com/MoshiMoshi0/TTController/wiki/ComputerStateProfile-config#StateType)
  * [Ports](https://github.com/MoshiMoshi0/TTController/wiki/ComputerStateProfile-config#Ports)
  * [Speed](https://github.com/MoshiMoshi0/TTController/wiki/ComputerStateProfile-config#Speed)
  * [EffectType](https://github.com/MoshiMoshi0/TTController/wiki/ComputerStateProfile-config#EffectType)
  * [EffectColors](https://github.com/MoshiMoshi0/TTController/wiki/ComputerStateProfile-config#EffectColors)
* [Examples](https://github.com/MoshiMoshi0/TTController/wiki/ComputerStateProfile-config#Examples)

<br>

---

<br>

# Format

```
{
  "StateType":  [<StateType>],
  "Ports": [<PortIdentifier>],
  "Speed": <byte?>,
  "EffectType": <string>,
  "EffectColors": [<LedColor>]
}
```

# Variables

## StateType
Determines state type that enables this profile

Allowed values:
<pre>"Boot", "Shutdown", "Suspend"</pre>

> If you want to update or add more profiles with **Boot** type, you need to modify `TTController.Service.exe.Config` file and remove `<add key="boot-profile-saved" value="true" />` line if its present or change its `value` to `false` and restart the service. This is to save the **Boot** profiles only once, otherwise they will blink when the service loads. 

| Required | Default value | Example 
|----------|---------------|--------
| **Yes** | <pre>"Shutdown"</pre> | <pre>"StateType": "Boot"</pre>

## Ports
List of [PortIdentifiers](https://github.com/MoshiMoshi0/TTController/wiki/ComputerStateProfile-config) controlled by this profile

Allowed values:
<pre>"Boot", "Shutdown", "Suspend"</pre>

| Required | Default value | Example 
|----------|---------------|--------
| **Yes** | <pre>[]</pre> | <pre>"Ports": [<br>    [9802, 8101, 1],<br>    [9802, 8101, 2]<br>]</pre>

## Speed
Speed to set the devices to when this profile is enabled

| Required | Default value | Example 
|----------|---------------|--------
| **No** | | <pre>"Speed": 35</pre>

## EffectType
Effect type name to set the devices to when this profile is enabled

| Required | Default value | Example 
|----------|---------------|--------
| **No** | | <pre>"EffectType": "Full"</pre>

## EffectColors
Effect type name to set the devices to when this profile is enabled

| Required | Default value | Example 
|----------|---------------|--------
| **Yes** if [EffectType](https://github.com/MoshiMoshi0/TTController/wiki/ComputerStateProfile-config#EffectType) is specified | <pre>[]</pre> | <pre>"EffectColors": [<br>    [255, 0, 0],<br>    [255, 0, 0],<br>    ...<br>]</pre>

# Examples
```json
{
  "StateType": "Shutdown",
  "Ports": [
    [9802, 8101, 1]
  ],
  "Speed": 35,
  "EffectType": "Full",
  "EffectColors": [
    [255, 0, 0]
  ]
}
```