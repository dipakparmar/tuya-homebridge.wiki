[![TEST](https://img.shields.io/badge/Docs-English-orange)](https://github.com/tuya/tuya-homebridge/wiki/How-to-Use-Tuya-Homebridge-Plugin?_source=6a2b624bdb6dce83dd246e014ccd0bcf)
[![TEST](https://img.shields.io/badge/Docs-中文-orange)](https://github.com/tuya/tuya-homebridge/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%E6%B6%82%E9%B8%A6-Homebridge-%E6%8F%92%E4%BB%B6)

With the Tuya Homebridge plugin, you can easily control smart devices connected to the Tuya IoT Cloud by using HomeKit. This tutorial describes how to install the Tuya official Homebridge plugin to connect smart devices and develop Homebridge plugins.

Click to watch the video on youtube.
[![image.png](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1625815835db2992fe5c3.png)](https://www.youtube.com/watch?v=YH6d-2VJMaU)

## Prerequisites

- You have installed Homebridge.
   Check out the [Official Homebridge docs](https://github.com/homebridge/homebridge/blob/master/README.md?_source=db0560c4f139fac4ef1f5d89e01cf841) and install Homebridge on your preferred system.  We have it installed on **[macOS](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-macOS?_source=ef9a2b4bd3529d39f262a4fa8bc76ca3)** and use the built-in Terminal to run commands. The following lists the options for installing Homebridge:

   * [Official Homebridge Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image/wiki/Getting-Started?_source=97e78b11a585edf02019ae3a2bee03a3)
   * [Install Homebridge on Raspbian](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Raspbian?_source=9fafe89d7cffdf4007985561396fae45)
   * [Install Homebridge on Debian or Ubuntu Linux](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Debian-or-Ubuntu-Linux?_source=4c97c2b3131bc1e2bb57dc25ae97ae28)
   * [Install Homebridge on Red Hat, CentOS or Fedora Linux](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Red-Hat%2C-CentOS-or-Fedora-Linux?_source=a9552e2230685b8c6521cb05d4b4324d)
   * [Install Homebridge on macOS](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-macOS?_source=ef9a2b4bd3529d39f262a4fa8bc76ca3)
   * [Install Homebridge on Windows 10](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Windows-10?_source=4dbc7419fb95ee155a837436a40296dd)
   * [Install Homebridge on Docker (Linux)](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Docker?_source=38a801bb0fe1f9fd638c1e061d919f42)
   * [Other Platforms](https://github.com/homebridge/homebridge/wiki/Other-Platforms?_source=b48d2ad264524b1a00ddd09959004147)

* You have created a cloud project of **Smart Home PaaS** type on the [Tuya IoT Platform](https://iot.tuya.com/cloud/?_source=681de17de8fab5904815ae7734942be6), added at least one device or one virtual device, and authorized your project to use related smart home APIs.  For more information, see [Tuya IoT Platform Configuration Guide Using Smart Home PaaS](https://developer.tuya.com/en/docs/iot/Platform_Configuration_smarthome?id=Kamcgamwoevrx&_source=6435717a3be1bc67fdd1f6699a1a59ac).
   > **Note**: You must use a cloud project created on or after May 25, 2021. If your cloud project of Smart Home PaaS type is created before May 25, 2021, you need to create a new project.



## Install the plugin

1. Open the **Terminal** on your Mac.

   <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16191602132dfd87f5eab.png" alt="Terminal" />

2. Install Tuya Homebridge plugin.

   > **Note**: If you encounter any problems with the installation, you may need to preface this command with `sudo` to make it run as an administrator.

   1. Install plugins.

        ```
        npm install homebridge-tuya-platform
        ```
   2. Wait for the plugin to install and check whether the installation is successful. For more information, see the video below.

      [<img src="https://asciinema.org/a/eYhi5T5Ht92TDplWU0j35k2Xg.svg" width="40%" />](https://asciinema.org/a/eYhi5T5Ht92TDplWU0j35k2Xg?autoplay=1)

## Edit the configuration file

Before you run the plugin, you need to edit the `config.json` file of the Homebridge plugin.

1. Navigate to the directory `homebridge-tuya-platform/config`. 

    ```
    cd ./node_modules/homebridge-tuya-platform/config
    ```

2. Edit the `config.json` file.

    ```
    vim config.json
    ```

3. Specify values for `options`.<span id="config"></span>

   <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622170243e741924d64f.png" height="500pt"/>

   - `username` and `password`: The username and password of the **Tuya Smart** or **Smart Life** app that you used to link devices on the [Tuya IoT Platform](https://iot.tuya.com/cloud/?_source=681de17de8fab5904815ae7734942be6).
   - `accessId` and `accessKey`: The **Access ID** and **Access Secret** of your cloud project respectively. Go to the [Tuya IoT Platform](https://iot.tuya.com/cloud/?_source=681de17de8fab5904815ae7734942be6) and select your cloud project. Click **Project Overview** and find the **Access ID** and **Access Secret**. 
  ![Image](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16220229068dc72e7ebd9.png)
   - `lang`: Keep the default value `en`.
   - `endPoint`: The availability zone of your cloud project that is available to the region of your Tuya Smart or Smart Life app account (**Now no need to select the endpoint, Plugin will automatically fetch it for you**). For more information about the availability zones, see [Correspondence of regions and availability zones](https://developer.tuya.com/en/docs/iot/Platform_Configuration_smarthome?id=Kamcgamwoevrx#title-4-Region%20%26%20Available%20Zone%20Correspondence).<span id="endpoint"></span>

      | Availability zone | Endpoint |
      | :---- | :---- |
      | America | https://openapi.tuyaus.com |
      | China | https://openapi.tuyacn.com |
      | Europe | https://openapi.tuyaeu.com |
      | India | https://openapi.tuyain.com |
      | Eastern America | https://openapi-ueaz.tuyaus.com |
      | Western Europe | https://openapi-weaz.tuyaeu.com |

   - `projectType`: The development method you chose when creating a project. For more information about the development method, see [Development Method](https://developer.tuya.com/en/docs/iot/project_introduction?id=Kakr0vhgtce9s&_source=3d67ff30ef11d5933429fcdf52734d69).
      - 1: Custom development
      - 2: Smart home PaaS
   - `appSchema`: The mobile app you used to link devices on the [Tuya IoT Platform](https://iot.tuya.com/cloud/?_source=681de17de8fab5904815ae7734942be6).
      - `tuyaSmart`: Tuya Smart app
      - `smartLife`: Smart Life app
   - `countryCode`: The [code of the country](https://countrycode.org/) you select on logging in to the Tuya Smart or Smart Life app.

4. Save and exit.


## Run the plugin

1. Navigate to the directory `homebridge-tuya-platform`.

	```
	cd ..
	```
2. Run the plugin.

	```
	homebridge -D -U ./config/ -P ./
	```
    [<img src="https://asciinema.org/a/KMdki4JjhW0sEmAqS6t3YBGtI.svg" width="60%" />](https://asciinema.org/a/KMdki4JjhW0sEmAqS6t3YBGtI?autoplay=1)
   
## Bridge to HomeKit

1. Open the **Home** app on your Apple device.
2. Pair with Homebridge by scanning the QR code printed in the step of running the plugin, or entering the 8-digit PIN code. You can also find the PIN code in the `config.json` file.

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622020689799f0e1884c.png" height="500pt"/>


## Control devices on HomeKit

Now, you can see and control all the smart devices connected to the Tuya Smart or Smart Life app on the HomeKit dashboard.

<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622018906a352b1e1ba6.png" height="500pt"/>


## Error code and troubleshooting

| Error code | Error message | Troubleshooting |
|:----|:----|:----|
| 1004 | sign invalid | Incorrect `accessId` or `accessKey`. To fix the error, see [Edit config.json](#config) file. |
| 1106 | permission deny | <ul><li> Your app account is not linked with your cloud project: Link devices by using the Tuya Smart or Smart Life app with your cloud project on the [Tuya IoT Platform](https://iot.tuya.com/cloud/?_source=681de17de8fab5904815ae7734942be6). For more information, see [Link devices by app account](https://developer.tuya.com/en/docs/iot/Platform_Configuration_smarthome?id=Kamcgamwoevrx&_source=5e53a597a94394c1cf2c91a662d48339#title-3-Link%20devices%20by%20app%20account).</li><li> Incorrect username or password: Enter the correct account and password of the Tuya Smart or Smart Life app in the **Account** and **Password** fields. Note that the app account must be the one you used to link devices with your cloud project on the [Tuya IoT Platform](https://iot.tuya.com/cloud/?_source=681de17de8fab5904815ae7734942be6).</li><li>Incorrect endpoint: See [Endpoint](#endpoint) and enter the correct endpoint.</li><li>Incorrect countryCode: Enter the [code of the country](https://countrycode.org/) you select on logging in to the Tuya Smart or Smart Life app.</li></ul> |
| 1100 | param is empty | `username` or `appSchema` is empty: See [Edit config.json](#config) file and enter the correct parameter. |
| 2017 | schema does not exist | Incorrect `appSchema` in `config.json`: See [Edit config.json](#config) file and enter the correct parameter. |
| 2406 | skill id invalid | <ul><li>Cloud project created before May 25, 2021: Your cloud project on the [Tuya IoT Platform](https://iot.tuya.com/cloud/?_source=681de17de8fab5904815ae7734942be6) should be created after May 25, 2021. Otherwise, you need to create a new project. For more information, see [Operation on the Tuya IoT Platform](https://developer.tuya.com/en/docs/iot/migrate-from-an-older-version?id=Kamee9wtbd00b&_source=916fd766b6b05bd472341f20e65e8874#title-3-Operation%20on%20the%20Tuya%20IoT%20Platform). </li><li>Incorret Aavailable Zone：</li><ul><li>Select all the **Available Zone**, for how to edit available zone paramter please refer to [Edit project details](https://developer.tuya.com/en/docs/iot/manage-projects?id=Ka49p0n8vkzm6&_source=77b1aad74cfff559810b2f6b938197a6#title-3-Edit%20project%20details). </li><li>Select the correct  **Available Zone** according to [Region & Available Zone Correspondence](https://developer.tuya.com/en/docs/iot/Platform_Configuration_smarthome?id=Kamcgamwoevrx#title-4-Region%20%26%20Available%20Zone%20Correspondence). </li></ul></li></ul>|
| 28841105 | No permissions. This project is not authorized to call this API | You have not authorized your cloud project to use the required APIs. Subscribe to the following required [API products](https://developer.tuya.com/en/docs/iot/applying-for-api-group-permissions?id=Ka6vf012u6q76&_source=b356e917280db7c6b94e2d8bab3f9a8d#title-2-Subscribe%20to%20cloud%20products) and [authorize your project to use them](https://developer.tuya.com/en/docs/iot/applying-for-api-group-permissions?id=Ka6vf012u6q76&_source=ca41dd21fcfba121836a891585cc94fc#title-3-Authorize%20projects%20to%20call%20the%20cloud%20product).   <ul><li>Authorization</li><li>Smart Home Devices Management</li><li>Smart Home Family Management</li><li>Smart Home Scene Linkage</li><li>Smart Home Data Service</li><li>Device Status Notification</li></ul> |


## FAQ


**Q: Will I be billed after the 1-year free trial of the API product expires?**

A: After expiration, you can renew the subscription for free. The Trial Edition allows you to use all free API products but puts limits on the quota of API calls. For more information about the quota, see [Pricing](https://developer.tuya.com/en/docs/iot/membership-service?id=K9m8k45jwvg9j&_source=bb1b5b405f43ab2b3c7a7cb9ca95773d).