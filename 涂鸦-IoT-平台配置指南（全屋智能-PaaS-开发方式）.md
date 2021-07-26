[![TEST](https://img.shields.io/badge/Docs-English-orange)](https://github.com/tuya/tuya-homebridge/wiki/Tuya-IoT-Platform-Configuration-Guide-Using-Smart-Home-PaaS)[![TEST](https://img.shields.io/badge/Docs-中文-orange)](https://github.com/tuya/tuya-homebridge/wiki/%E6%B6%82%E9%B8%A6-IoT-%E5%B9%B3%E5%8F%B0%E9%85%8D%E7%BD%AE%E6%8C%87%E5%8D%97%EF%BC%88%E5%85%A8%E5%B1%8B%E6%99%BA%E8%83%BD-PaaS-%E5%BC%80%E5%8F%91%E6%96%B9%E5%BC%8F%EF%BC%89)


本主题介绍如何在涂鸦 IoT 平台上创建项目，并通过涂鸦智能或智能生活账号连接设备。

## 前提条件

已注册[**涂鸦智能**或**智能生活**](https://developer.tuya.com/cn/docs/iot/tuya-smart-app-smart-life-app-advantages?id=K989rqa49rluq#title-1-App%20%E4%B8%8B%E8%BD%BD)账号。

## 创建项目


1. 登录 [涂鸦 IoT 平台](https://iot.tuya.com/)。
2. 在左侧导航栏中，单击**云开发**。
3. 在出现的页面上，点击**创建云项目**。
4. 在**创建项目**对话框中，配置**项目名称**、**项目描述**、**服务行业**和**可用区域**。在 **开发方法** 下拉列表中选择**全屋智能 PaaS**。

	> **说明：** 在 **涂鸦智能**或**智能生活** App，**我的** > **设置** > **账号与安全**>**账号所在地**查询所在地信息，在**可用区域**填入对应可用地区即可。详细对应关系请参见文末**账号所在地和可用区域对应关系**。


	<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622274180fca85699e8a.png" height="300pt"/>
5. 点击**创建** 继续项目配置。
6. 在**批量授权 API 产品**中，选择**设备状态通知** API。
    
    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622432517ed64fcb79c3.png" height="500pt"/>

    >**注意：** **全屋智能 PaaS** 产品 API 已默认选择。
7. 单击**开通授权**。
   
## 获取授权密钥

点击创建的项目，进入**项目概览**页面，获取用于进行 API 调用的**授权密钥**。

<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622432882e294cc4cd3d.png" height="300pt"/>

## 通过 App 账号连接设备

通过您的 App 帐户连接设备并将**设备列表**中的**设备 ID**复制到剪贴板，以便稍后添加 `device_id` 参数值。

1. 登录 **设备** 页面。
2. 点击**关联涂鸦 App 账号** > **添加 App 账号**。
    ![image.png](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/162642040475895b05c95.png)
3. 使用**涂鸦智能**或**智能生活** App 扫描二维码。

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622433177992e1ebc599.png" height="300pt"/>
4. 在您​​的**涂鸦智能**或**智能生活** App 上点击**确认**。
5. 导航至**全部设备**页签。您可以查看通过您的**涂鸦智能**或**智能生活**账号关联的设备。

## 账号所在地和可用区域对应关系

如果您通过涂鸦智能或智能生活 App 连接涂鸦云开发项目， 那么您需要根据您在注册涂鸦智能或智能生活 App时选择的**账号所在地**，选择对应的云开发项目的**可用区域**。

- 账号所在地:  您注册涂鸦智能或智能生活 App 时选择的地域。您可以在 App 的 **我的** > **设置** > **账号和安全**>**账号所在地**获取该信息。
   
    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/162486305840c2cf9a0fc.jpg"  height="500pt"/>


- 可用区域: 云开发项目所连接的云服务器。您必选根据您在注册涂鸦智能或智能生活 App时选择的**账号所在地** 选择对应的云服务器，否则会无法连接涂鸦 IoT 平台。
    ![image.png](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1624863418292bcff3029.png)

账号所在地（App）和可用区域（云开发项目）的对应关系如下：

|账号所在地|可用区域|
|:----|:----|
|中国|中国区|
|日本|美国区|
|韩国|美国区|
|泰国|美国区|
|越南|美国区|
|印度尼西亚|美国区|
|新西兰|美国区|
|加拿大|美国区|
|巴西|美国区|
|哥伦比亚|美国区|
|阿根廷|美国区|
|墨西哥|美国区|
|沙特阿拉伯|欧洲区|
|土耳其|欧洲区|
|肯尼亚|欧洲区|
|埃及|欧洲区|
|南非|欧洲区|
|俄罗斯|欧洲区|
|澳大利亚|欧洲区|
|德国|欧洲区|
|法国|欧洲区|
|西班牙|欧洲区|
|英国|欧洲区|
|意大利|欧洲区|