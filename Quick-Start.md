Quick start guide to get you set up Ant Media Server and try Ultra-Low Latency in few mins. Please follow the steps below. 

> This documentation is for the Ubuntu Linux distribution.

**Prerequisites**
- Access VPS Server
- Domain or Subdomain for Ant Media Server

**There are 5 steps for Quick Start in Ultra-Low Latency Demo.**

* Step - 1 - Download Ant Media Server
* Step - 2 - Download Installation Script
* Step - 3 - Install Ant Media Server
* Step - 4 - Install SSL in Ant Media Server domain/subdomain
* Step - 5 - Try Ultra-Low Latency Publish/Play

### Step - 1 - Download Ant Media Server

After purchasing the license, you can see Ant Media latest stable version in [Download page](https://antmedia.io/my-account/downloads/). 

### Step - 2 - Download Installation Script

Download the install_ant-media-server.sh shell script.

    wget https://raw.githubusercontent.com/ant-media/Scripts/master/install_ant-media-server.sh
    chmod 755 install_ant-media-server.sh

### Step - 3 - Install Ant Media Server

Install Ant Media Server with an install script as follows.

    sudo ./install_ant-media-server.sh [ANT_MEDIA_SERVER_INSTALLATION_FILE] 
    For example:
    sudo ./install_ant-media-server.sh ant-media-server-enterprise-1.9.0-20191127_1810.zip

> Installation script and AMS file should be same folder.

### Step - 4 - Install SSL in your Ant Media Server domain

Go to the folder where Ant-Media-Server is installed. Default directory is /usr/local/antmedia
    
    cd /usr/local/antmedia

Run ./enable_ssl.sh script in AMS folder.

    sudo ./enable_ssl.sh -d {DOMAIN_NAME}

For detailed information about SSL Enable follow [this documentation](https://github.com/ant-media/Ant-Media-Server/wiki/How-to-Enable-SSL-for-Ant-Media-Server-%3F).

### Step - 5 - Try Ultra-Low Latency Publish/Play

In WebRTC -> WebRTC tech. you can access average 0.5 seconds latency. This means very close to real-time. 

WebRTC Publish page:
https://your-domain-address.com:5443/WebRTCAppEE/index.html

WebRTC Play page:
https://your-domain-address.com:5443/WebRTCAppEE/player.html

![](https://i1.wp.com/antmedia.io/wp-content/uploads/2018/04/webrtc_low_latency.jpeg)

> Note: Don't forget that the stream names on the publish and play pages should be the same.

**Conclusion:**

This quick start, not detailed documentation. It's basics of how to try Ultra-Low Latency in Ant Media Server. If you have any problem, don't be hesitate to [contact us](https://antmedia.io/#contact).  