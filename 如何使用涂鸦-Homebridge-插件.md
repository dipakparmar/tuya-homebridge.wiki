[![TEST](https://img.shields.io/badge/Docs-English-orange)](https://github.com/tuya/tuya-homebridge/wiki/How-to-Use-Tuya-Homebridge-Plugin)
[![TEST](https://img.shields.io/badge/Docs-中文-orange)](https://github.com/tuya/tuya-homebridge/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%E6%B6%82%E9%B8%A6-Homebridge-%E6%8F%92%E4%BB%B6)

通过涂鸦 Homebridge 插件，您可以使用 HomeKit 轻松控制连接到涂鸦涂鸦 IoT 平台的智能设备。本教程中，我们将向您展示如何使用 HomeKit 安装涂鸦官方 Homebridge 插件和控制智能设备。

**点击下方图片，观看操作视频。**

[![Youtube](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16287698182ee7461baca.png)](https://www.bilibili.com/video/BV1cP4y1t7X7?zw)

## 前提条件

- 安装 Homebridge。
	查看 [Official Homebridge docs](https://github.com/homebridge/homebridge/blob/master/README.md) 并在您的系统上安装 Homebridge。本示例基于 **[macOS](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-macOS)** 。其他平台安装 Homebridge 的教程如下：

    * [官方 Homebridge 树莓派镜像](https://github.com/homebridge/homebridge-raspbian-image/wiki/Getting-Started)
    * [在 Raspbian 上安装 Homebridge](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Raspbian)
    * [在 Debian 或 Ubuntu Linux 上安装 Homebridge](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Debian-or-Ubuntu-Linux)
    * [在 Red Hat、CentOS 或 Fedora Linux 上安装 Homebridge](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Red-Hat%2C-CentOS-or-Fedora-Linux)
    * [在 macOS 上安装 Homebridge](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-macOS)
    * [在 Windows 10 上安装 Homebridge](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Windows-10)
    * [在 Docker (Linux) 上安装 Homebridge](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Docker)
    * [其他平台](https://github.com/homebridge/homebridge/wiki/Other-Platforms)

* 已在 [涂鸦 IoT 平台](https://iot.tuya.com/) 创建全屋智能云开发项目，至少已添加 1 台设备或 1 台虚拟设备，并且已经为项目订阅相关智能家庭授权 API。 关于如何创建云开发项目，请参考 [涂鸦 IoT 平台配置指南（全屋智能 PaaS 开发方式）](https://developer.tuya.com/cn/docs/iot/Platform_Configuration_smarthome?id=Kamcgamwoevrx)。
    >**注意**：请使用 2021 年 5 月 25 日及以后创建的云开发项目进行操作。如果创建的云开发项目日期早于 2021 年 5 月 25 日，请重新创建一个项目。



## 安装插件

1. 在 Mac 上打开 **Terminal**。

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16191602132dfd87f5eab.png" alt="Terminal" />

2. 安装涂鸦 Homebridge 插件。

   > **说明**：如果您在安装过程中遇到任何问题，您可能需要在此命令前加上 `sudo` 以管理员身份运行。

   1. 安装插件。
   
        ``
        npm install homebridge-tuya-platform
        ``
   2. 等待插件安装，检查是否安装成功。有关更多信息，请参阅下面的视频。

      [<img src="https://asciinema.org/a/eYhi5T5Ht92TDplWU0j35k2Xg.svg" width="40%" />](https://asciinema.org/a/eYhi5T5Ht92TDplWU0j35k2Xg?autoplay=1)
      
##  编辑配置文件

使用前需要编辑 Homebridge 插件的`config.json`文件。

1. 登录 `homebridge-tuya-platform/config`。
    ``
    cd ./node_modules/homebridge-tuya-platform/config
    ``
2. 编辑`config.json` 文件。
    ``
    vim config.json
    ``
3. 配置`options` 参数值。<span id="config"></span>

      <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622170243e741924d64f.png" height="500pt"/>

	- `username` 和 `password`：您在 [涂鸦 IoT 平台](https://iot.tuya) 上用于链接设备的 **涂鸦智能** 或 **智能生活** 账号的用户名和密码。
	- `accessId` 和 `accessKey`：分别是您的项目的 **Access ID** 和 **Access Secret**。进入[涂鸦 IoT 平台](https://iot.tuya.com/cloud/)，在目标项目的 **概况**>**云应用授权密钥** 查看 **Access ID** 和 **Access Secret**。
	![image.png](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1628768554014c2b92760.png)
	- `lang`：保留默认值 `en`。
	- `endPoint`：您的涂鸦智能或智能生活 App 账号所在地对应云开发项目可用区域的云服务器地址。账号所在地和可用区域对应关系参见[账号所在地和可用区域对应关系](https://developer.tuya.com/cn/docs/iot/Platform_Configuration_smarthome?id=Kamcgamwoevrx#title-4-%E8%B4%A6%E5%8F%B7%E6%89%80%E5%9C%A8%E5%9C%B0%E5%92%8C%E5%8F%AF%E7%94%A8%E5%8C%BA%E5%9F%9F%E5%AF%B9%E5%BA%94%E5%85%B3%E7%B3%BB)。<span id="endpoint"></span>
	
		|地区 |Endpoint|
		| :---- | :---- |
		|美国 | https://openapi.tuyaus.com |
		|中国 | https://openapi.tuyacn.com |
		|欧洲 | https://openapi.tuyaeu.com |
		|印度 | https://openapi.tuyain.com |
		|美洲东部 | https://openapi-ueaz.tuyaus.com |
		|西欧 | https://openapi-weaz.tuyaeu.com |
	
	- `projectType`：您在创建项目时选择的开发方式。开发方式详见 [开发方式](https://developer.tuya.com/cn/docs/iot/project_introduction?id=Kakr0vhgtce9s)。
		- 1：自定义开发
		- 2：全屋智能 PaaS
	- `appSchema`：您在涂鸦 IoT 平台上用于连接设备的 App。
		- tuyaSmart：涂鸦智能 App
		- smartLife：智能生活 App
	- `countryCode`：您在登录涂鸦智能或智能生活 App 时所选的国家或地区的 [国家代码](https://countrycode.org/)。

4.保存并退出。


## 运行插件

1. 回到 `homebridge-tuya-platform` 目录。

	`cd ..`
2. 运行插件。

	`homebridge -D -U ./config/ -P ./`

[<img src="https://asciinema.org/a/KMdki4JjhW0sEmAqS6t3YBGtI.svg" width="60%" />](https://asciinema.org/a/KMdki4JjhW0sEmAqS6t3YBGtI?autoplay=1)
   
## 连接 HomeKit

1. 在您的 Apple 设备上打开**家庭**。
2. 通过扫描运行插件步骤中打印的二维码或输入 8 位 PIN 码与 Homebridge 配对。您还可以在 `config.json` 文件中找到 PIN 码。

	<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622020689799f0e1884c.png" height="500pt"/>


## 在 HomeKit 上控制设备

现在，您可以在 HomeKit 仪表板上查看和控制连接到涂鸦智能或智能生活 App 的所有智能设备。

<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622018906a352b1e1ba6.png" height="500pt"/>


## 常见错误码和解决方法

|错误码|错误信息|解决办法|
|:----|:----|:----|
|1004| sign invalid| 未正确填写 accessId 和 accessKey。填写方法参见 [配置 config.json 文件](#config) 。
|1106|permission deny|<ul><li> App 账号和云开发项目未关联：确保涂鸦智能或智能生活 App 和云开发项目关联，关联方法参见 [通过 App 账号添加设备](https://developer.tuya.com/cn/docs/iot/Platform_Configuration_smarthome?id=Kamcgamwoevrx#title-3-%E9%80%9A%E8%BF%87%20App%20%E8%B4%A6%E5%8F%B7%E8%BF%9E%E6%8E%A5%E8%AE%BE%E5%A4%87)。</li><li> username 或 password 错误: 使用您关联云开发项目对应涂鸦智能或智能生活 App 的用户名和密码.</li><li>endpiont 错误: 参见 [Endpoint](#endpoint) 填写正确的 Endpoint 信息。</li><li>countycode 错误: 填写您在登录涂鸦智能或智能生活 App 时所选的国家或地区的[国家代码](https://countrycode.org/)。</li></ul>|
|1100|param is empty| username 或者 appSchema 参数为空，请参照 [配置 config.json 文件](#config) 正确填写。
|2017|schema does not exist| 配置文件 config.json 中 appSchema 填写错误，请参照 [配置 config.json 文件](#config) 正确填写。| 
| 2406 | skill id invalid | <ul><li>项目创建时间早于 2021 年 5月 25 日：若云开发项目创建时间早于该日期，请参考 [IoT 平台操作](https://developer.tuya.com/cn/docs/iot/migrate-from-an-older-version?id=Kamee9wtbd00b#title-3-%E6%B6%82%E9%B8%A6%20IoT%20%E5%B9%B3%E5%8F%B0%E6%93%8D%E4%BD%9C) 新建一个云开发项目。</li><li>云开发项目可用区域选择错误：<ul><li>编辑项目信息添加所有的**可用区域**。项目信息编辑方法参见[编辑项目信息](https://developer.tuya.com/cn/docs/iot/manage-projects?id=Ka49p0n8vkzm6#title-3-%E7%BC%96%E8%BE%91%E9%A1%B9%E7%9B%AE%E4%BF%A1%E6%81%AF)。</li><li>根据[账号所在地和可用区域对应关系](https://developer.tuya.com/cn/docs/iot/Platform_Configuration_smarthome?id=Kamcgamwoevrx#title-4-%E8%B4%A6%E5%8F%B7%E6%89%80%E5%9C%A8%E5%9C%B0%E5%92%8C%E5%8F%AF%E7%94%A8%E5%8C%BA%E5%9F%9F%E5%AF%B9%E5%BA%94%E5%85%B3%E7%B3%BB)选择正确的**可用区域**。</li></ul></li></ul>|
| 28841105 |No permissions. This project is not authorized to call this API| 部分必须的 API 未授权，请[开通云产品](https://developer.tuya.com/cn/docs/iot/applying-for-api-group-permissions?id=Ka6vf012u6q76#title-2-%E5%BC%80%E9%80%9A%E4%BA%91%E4%BA%A7%E5%93%81)并[为项目授权](https://developer.tuya.com/cn/docs/iot/applying-for-api-group-permissions?id=Ka6vf012u6q76#title-3-%E6%8E%88%E4%BA%88%E9%A1%B9%E7%9B%AE%E4%BA%91%E4%BA%A7%E5%93%81%E8%B0%83%E7%94%A8%E6%9D%83%E9%99%90)。本教程需要开通以下 API：<ul><li>授权管理</li><li>全屋智能设备管理</li><li>全屋智能家庭管理</li><li>全屋智能场景联动</li><li>全屋智能数据服务</li><li>设备状态通知</li></ul>|


## 常见问题


**Q：涂鸦云开发项目的 API 产品有免费1年试用期，到期后是否要收费呢？**

A：1 年到期后可以更新免费订阅功能，继续使用免费 API 产品。开发者在开通云开发体验版账号后可以试用所有免费 API 产品，但会有用量限制，详细用量限制请参考 [产品定价](https://developer.tuya.com/cn/docs/iot/membership-service?id=K9m8k45jwvg9j)。