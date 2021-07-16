
[![TEST](https://img.shields.io/badge/Docs-English-orange)](https://github.com/tuya/tuya-homebridge/wiki/How-to-Develop-a-New-Driver)[![TEST](https://img.shields.io/badge/Docs-中文-orange)](https://github.com/tuya/tuya-homebridge/wiki/%E5%A6%82%E4%BD%95%E5%BC%80%E5%8F%91%E4%B8%80%E4%B8%AA%E6%96%B0%E9%A9%B1%E5%8A%A8)

## How to implement plugins

<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16191600887aaa687d0e4.png" alt="Plugin development" style="zoom:130%;" />

## Pay attention to several JSON files

* The entry file `index.js`. Add your desired accessory type to the `addAccessory()` function and create the `xx_accessy.js` file.

<img src="https://images.tuyacn.com/app/Hanh/index.js.png" alt="JSON file" style="zoom:130%;" />

* The `xx_accessory.js` file. In this file, traverse your newly created function in `refreshAccessoryServiceIfNeed()` and get the `Characteristic` corresponding to a service.

<img src="https://images.tuyacn.com/app/Hanh/xx_accessory.js.png" alt="JSON file" style="zoom:130%;" />

* The `tuyaopenapi.js` file contains device related APIs.
* The `tuyamqttapi.js` file supports the MQTT service.

## Common issues

For more information about Homebridge installation, see the **Common Issues** in the [Homebridge](https://github.com/homebridge/homebridge/blob/master/README.md#common-issues) repo.

## Tuya Open API

- `login(username, password)`: Login to the Tuya IoT Platform.
- `getDeviceList()`: Gets all the devices under an account's asset. (Devices correspond to accessories)
- `get_assets()`: Gets the available assets.
- `getDeviceIDList(assetID)`: Queries the list of device IDs under an asset.
- `getDeviceFunctions(deviceID)`: Gets the instruction set.
- `getDeviceInfo(deviceID)`: Gets the information of single device.
- `getDeviceListInfo(devIds = [])`: Gets the information of multiple devices.
- `getDeviceStatus(deviceID)`: Gets the status of single device.
- `getDeviceListStatus(devIds = [])`: Gets the status of multiple devices.
- `sendCommand(deviceID, params)`: Sends commands to a device.

For more info, please check the [Tuya Open API docs](https://developer.tuya.com/en/docs/cloud/?_source=2e646f88eae60b7eb595e94fc3866975).

## MQTT

- `start()`: Starts MQTT.
- `stop()`: Stops MQTT.
- `addMessageListener(listener)`: Adds callbacks.
- `removeMessageListener(listener)`: Removes callbacks.