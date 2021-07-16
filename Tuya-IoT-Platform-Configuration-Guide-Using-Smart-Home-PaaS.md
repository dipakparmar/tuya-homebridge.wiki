[![TEST](https://img.shields.io/badge/Docs-English-orange)](https://github.com/tuya/tuya-homebridge/wiki/Tuya-IoT-Platform-Configuration-Guide-Using-Smart-Home-PaaS)[![TEST](https://img.shields.io/badge/Docs-中文-orange)](https://github.com/tuya/tuya-homebridge/wiki/%E6%B6%82%E9%B8%A6-IoT-%E5%B9%B3%E5%8F%B0%E9%85%8D%E7%BD%AE%E6%8C%87%E5%8D%97%EF%BC%88%E5%85%A8%E5%B1%8B%E6%99%BA%E8%83%BD-PaaS-%E5%BC%80%E5%8F%91%E6%96%B9%E5%BC%8F%EF%BC%89)

This topic describes creating a  project on the Tuya IoT platform and connecting devices by your Tuya Smart or Smart Life account.

## Prerequisites

Registrate [Tuya Smart or Smart Life app](https://developer.tuya.com/en/docs/iot/tuya-smart-app-smart-life-app-advantages?id=K989rqa49rluq#title-1-Download).

## Create a project

1. Log in to the [Tuya IoT Platform](https://iot.tuya.com/).
2. In the left navigation bar, click **Cloud** > **Projects**.
3. On the page that appears, click **Create**.
4. In the **Create Project** dialog box, configure **Project Name**, **Description**, **Industry**, and **Availability Zone**. In the **Development Method** field, select **Smart Home PaaS** from the dropdown list.
	> **Note:** Open Tuya Smart or Smart Life app, tap **Me** > **Settings** > **Account and Security** and find **Region**. Select the region corresponding location as **Availability Zone** accordingly. More information see **Region & Available Zone Correspondence** at the end of this topic.
	
	<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622030427d285b460b84.png" height="300pt"/>

5. Click **Create** to continue project configuration.
6. In **Configuration Wizard**, select **Device status notification** API. 
    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622125804d11f95a118f.png" height="500pt"/>
    > **Note:** **Smart Home PaaS** API has been selected as default.
7. Click **Authorize**.
   
## Get authorization key

Click the created project to enter the **Project Overview** page and get the **Authorization Key** used to make API calls. 

<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/162208268849af51b8af3.png" height="300pt"/>

## Link devices by app account

Link devices by your app account and copy the **Device ID** in the **Device List** to the clipboard for specifying `device_id` later.

1. Navigate to the **Link Devices** tab.
2. Click **Link devices by App Account** > **Add App Account**.
    ![app account.png](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/goat/20210407/0b29081957d64fc7b4babb676674b03f.png)
3. Scan the QR code that appears using the **Tuya Smart** app or **Smart Life** app. 
    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16220137160a864a6099d.png" height="300pt"/>
4. Click **Confirm** on your **Tuya Smart** or **Smart Life** app. 
5. Navigate to the **Device List** tab. You can find the devices that have been added through your **Tuya Smart** or **Smart Life** account.
	![image.png](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/goat/20210407/cf3e32f2f42548188e406e45b852ef6a.png)

## Region & Available Zone Correspondence
If you use a Tuya Smart or Smart Life app account to link with the Tuya IoT cloud project, you need to select the **Available Zone** according to the **Region** you chose for Tuya Smart or Smart Life account registration.

- Region:  The location you chose when registering a Tuya Smart or Smart Life account.  On Tuya Smart or Smart Life app, tap **Me** > **Settings** > **Account and Security**>**Region**.
  
     <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1624851876c6a796f629d.png"  height="500pt"/>


- Available Zone: The server your cloud project connected to. You must select the corresponding server in terms of the region of the Tuya Smart or Smart Life app, otherwise, you will fail to link your app account into the Tuya IoT Platform.
    ![c74fc237-d052-48b8-a6d1-1578f1633ead.png](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16248519072dda58326b7.png)

The correspondence of available zone( cloud project ) and  region (App) as below:

| Region| Availability Zone |
|:----|:----|
| Australia           | Europe  |
| Egypt               | Europe  |
| France              | Europe  |
| Germany             | Europe  |
| Italy               | Europe  |
| Kenya               | Europe  |
| Russia              | Europe  |
| Saudi Arabia | Europe  |
| South Africa        | Europe  |
| Spain               | Europe  |
| Turkey              | Europe  |
| United Kingdom      | Europe  |
| Argentina           | America |
| Brazil              | America |
| Canada              | America |
| Columbia            | America |
| Indonesia           | America |
| Japan               | America |
| Korea               | America |
| Mexico              | America |
| New Zealand         | America |
| Thailand            | America |
| Vietnam             | America |
| China               | China   |