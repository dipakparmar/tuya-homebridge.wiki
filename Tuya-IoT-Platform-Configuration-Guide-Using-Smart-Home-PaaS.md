[![TEST](https://img.shields.io/badge/Docs-English-orange)](https://github.com/tuya/tuya-homebridge/wiki/Tuya-IoT-Platform-Configuration-Guide-Using-Smart-Home-PaaS?_source=d8fba44feeef4757f7f22a14c2295f3f)[![TEST](https://img.shields.io/badge/Docs-中文-orange)](https://github.com/tuya/tuya-homebridge/wiki/%E6%B6%82%E9%B8%A6-IoT-%E5%B9%B3%E5%8F%B0%E9%85%8D%E7%BD%AE%E6%8C%87%E5%8D%97%EF%BC%88%E5%85%A8%E5%B1%8B%E6%99%BA%E8%83%BD-PaaS-%E5%BC%80%E5%8F%91%E6%96%B9%E5%BC%8F%EF%BC%89)

This topic describes how to create a project on the [Tuya IoT Platform](https://iot.tuya.com/?_source=b9f0a0da0a32d911099e4862d12109dd), and connect to devices through the Tuya Smart app or the Smart Life app.

## Prerequisites

You have registered an account on the [**Tuya Smart** or **Smart Life**](https://developer.tuya.com/en/docs/iot/tuya-smart-app-smart-life-app-advantages?id=K989rqa49rluq&_source=b65b320441f89ad44db28152110d701d#title-1-Download) app.

## Create a project

1. Log in to the [Tuya IoT Platform](https://iot.tuya.com/?_source=b9f0a0da0a32d911099e4862d12109dd).
2. In the left-side navigation bar, choose **Cloud**.
3. On the page that appears, click **Create Cloud Project**.
4. In the **Create Project** dialog box, set **Project Name**, **Description**, **Industry**, **Development Method**, and **Availability Zone**. From the **Development Method** drop-down list, select **Smart Home**.

   > **Note**: Open the **Tuya Smart** or **Smart Life** app. Tap **Me** and the **Setting** icon in the top right corner of the page, and find **Account and Security**. The **Region** field is what to be entered in **Availability Zone**. For more information about the availability zones, see **Correspondence of regions and availability zones**.


   <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622030427d285b460b84.png" height="350pt"/>

5. Click **Create** to complete project creation.
6. On the **Authorize API Products** page, subscribe to the API product **Device status notification**.
   <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1635307284f7e8a7381eb.png" height="500pt"/>
   > **Note**: **Smart home** API products have been selected by default.
7. Click **Authorize**.

## Get authorization key

Click the newly created project to enter the **Project Overview** page and get the **Authorization Key** used to make API requests.

<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/162208268849af51b8af3.png" height="300pt"/>

## Link devices by app account

Link the device by your app account and copy the **Device ID** on the **Device List** page as the value of `device_id`.

1. Go to the **Devices** page.
2. Choose **Link Tuya App Account** > **Add App Account**. ![image.png](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16272719727a6df1eb14f.png)
3. Scan the QR code with the **Tuya Smart** app or **Smart Life** app.

   <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16220137160a864a6099d.png" height="300pt"/>

4. Click **Confirm login** on the **Tuya Smart** app or **Smart Life** app.
5. Click the **All Devices** tab. You can see the devices linked with your **Tuya Smart** app or **Smart Life** app account.

## Correspondence of regions and availability zones

If you access the Tuya IoT Cloud by using the **Tuya Smart** app or **Smart Life** app, you need to select the **availability zone** of the cloud development project. This availability zone is the **Region** that you have selected when you register the account of the **Tuya Smart** app or **Smart Life** app.

- Region: the region you have selected when you register the account of the **Tuya Smart** app or **Smart Life** app. Open the **Tuya Smart** app or **Smart Life** app. Tap **Me** and then the **Setting** icon in the top right corner of the page, and find **Account and Security**. The **Region** is what to be entered in **Availability Zone**.
   <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1624851876c6a796f629d.png"  height="450pt"/>


- Availability zone: the cloud server connected to the cloud development project. You must select the cloud server that serves workloads in the specified **region**. This region is specified when you register the account of the **Tuya Smart** app or **Smart Life** app. Otherwise, you will not be able to access the [Tuya IoT Platform](https://iot.tuya.com/?_source=b9f0a0da0a32d911099e4862d12109dd).

   <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16248519072dda58326b7.png"  height="350pt"/>

### Correspondence of regions (of apps) and availability zones (of cloud development projects)

| Region | Availability zone |
|:----|:----|
| China | China |
| Japan | America |
| Korea | America |
| Thailand | America |
| Vietnam | America |
| Indonesia | America |
| New Zealand | America |
| Canada | America |
| Brazil | America |
| Colombia | America |
| Argentina | America |
| Mexico | America |
| Saudi Arabia | Europe |
| Turkey | Europe |
| Kenya | Europe |
| Egypt | Europe |
| South Africa | Europe |
| Russia | Europe |
| Australia | Europe |
| Germany | Europe |
| France | Europe |
| Spain | Europe |
| United Kingdom | Europe |
| Italy | Europe |