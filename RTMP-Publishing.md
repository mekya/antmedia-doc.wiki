* [Publish with a Desktop Software (OBS, XSplit, Wirecast)](#publish-with-a-desktop-software---open-broadcaster-software)
* [Publish with a Hardware Encoder (Teradek, Tricaster, Gosolo)](#publish-with-a-hardware-encoder---teradek-vidiu-pro)
* [Publish with a Mobile App - (Android, iOS)]()

# Publish with a Desktop Software - Open Broadcaster Software 

OBS(Open Broadcaster Software) is free and open source software for video recording and live streaming. You can use either your PC’s embedded camera or externally connected camera as a video source with OBS. Sound sources also can be configured. 

Let’s have a look at step by step how to use OBS for streaming:

### 1. Install the OBS 
Download Open Broadcaster Software from [obsproject.com](https://obsproject.com/) and Install it. There are distributions for Windows, Mac and Linux.

### 2. Provide Sources
Open the OBS and by default OBS starts to capture from your built-in camera if exists. You can add or remove video/audio source from Sources section. OBS is very powerful tool and it has many features. You can google about [getting professional with OBS](https://www.google.com/search?q=getting+professional+with+OBS)

![OBS (Open Broadcaster Software) interface](https://ant-media.github.io/Ant-Media-Server/doc/images/obs_screenshot.jpg)

### 3. Configure OBS
We're assuming that your Ant Media Server accepts all streams. (There is no any security option enabled.)

* Click `Settings` in the OBS Window and then Select `Stream` on the left side menu
* Choose `Custom Streaming Server` in the `Stream Type` dropdown menu.
* In the URL box, type your RTMP URL without stream id. It's like `rtmp://your_server_domain_name/LiveApp`
* In the Stream key, you can write any stream id because we assume that no security option is enabled. 

![OBS (Open Broadcaster Software) Stream Configuration](https://ant-media.github.io/Ant-Media-Server/doc/images/OBS_Configuration.png) 

### 4: Start Streaming
Close `Settings` window and just click the “Start Streaming” button in the main window of OBS.

![OBS (Open Broadcaster Software) interface](https://ant-media.github.io/Ant-Media-Server/doc/images/obs_screenshot.jpg)

Congrats. You're publishing Live Stream with OBS. 

> Quick Link: [Learn How to Play Live Streams](Playing-Live-Streams)

# Publish with a Hardware Encoder - Teradek Vidiu Pro
Teradek Vidiu Pro is fully compatible with Ant Media Server.  Let’s have a look at step by step how to use Teradek Vidiu Pro for streaming, firstly start by powering the Teradek Vidiu Pro

### 1. Connect to Teradek Vidiu Pro WiFi Network. 
It creates a WiFi network with name VidiU−XXXXX. Connect that network with your computer and go to the 172.16.1.1 on your browser.

![Connect Teradek's WiFi Network](https://ant-media.github.io/Ant-Media-Server/doc/images/vidiu_pro_console.png)

Click “Settings” button on the top right and then click “Network” item in the screen.

![Configure Network Settings of Teradek Vidiu](https://ant-media.github.io/Ant-Media-Server/doc/images/configure_vidiu_network_button.png)

### 2. Configure Wireless Network Connection of Teradek Vidiu Pro
* Click the WiFi item. Choose “Client”  mode and Click “Browse” button to lookup the WiFi networks around.

![Configure WiFi of Teradek Vidiu](https://ant-media.github.io/Ant-Media-Server/doc/images/set_vidiu_pro_wifi_connectivity.png)

* Choose the WiFi you would like Teradek Vidiu Pro to connect.

![Choose WiFi from list on Teradek Vidiu](https://ant-media.github.io/Ant-Media-Server/doc/images/choose_wifi_for_vidiu_pro.png)

* Enter the password of the WiFi network and click “Apply” button on the top right. Then Restart Teradek Vidiu Pro

* Connect to the same wireless network on your computer and check the IP address of the Teradek Vidiu Pro from device’s LED screen.  Press Menu button on the device. Menu button is a joystick button as well. So go to the Network Settings > WiFi > Info to see the IP address of the device

Sometimes you may need to power off / on the Teradek Vidiu Pro.

### 3. Configure Broadcasting Settings
* Click the `Broadcast` item on the `Settings` screen

![Configure broadcast settings of Teradek Vidiu](https://ant-media.github.io/Ant-Media-Server/doc/images/configure_broadcasting_settings_vidiu_pro.png)

* Choose `Manual` from Mode then Enter Ant Media Server address to `RTMP Server URL` and write name of the stream id to `Stream` box

![Write Ant Media Server URL on Teradek Vidiu Pro broadcast configuration](https://ant-media.github.io/Ant-Media-Server/doc/images/write_ant_media_server_url_to_vidiu_pro.png)

Click `Apply` button on the top right again.

![Save broadcast settings of Teradek Vidiu Pro](https://ant-media.github.io/Ant-Media-Server/doc/images/apply_settings_vidiu_pro.png)

Your device configuration is OK now.

### 4. Start Broadcasting
* Connect the HDMI cable between HDMI source (camera, television or computer) and Teradek Vidiu Pro HDMI.

* Wait until to see the `Ready` text appears on the right top of Teradek Vidiu Pro’s LED screen. Then press `Start/Stop` button on the device, a message appears on the device asking confirmation about starting the broadcast. Press `Yes` and  then broadcasting starts.

Congrats. You're publishing with Teradek Vidiu Pro to Ant Media Server. 

