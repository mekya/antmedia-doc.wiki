Quick start guide to get you set up Ant Media Server and try Ultra-Low Latency in few mins. For a step-by-step guide, please follow the steps below. 

> This documentation is for the Ubuntu Linux distribution.

### Prerequisites
- Access VPS Server
- Domain or Subdomain for Ant Media Server

### There are 5 steps for Quick Start in Ultra-Low Latency Demo.

* Step - 1 - Download Ant Media Server
* Step - 2 - Download Installation Script
* Step - 3 - Install Ant Media Server
* Step - 4 - Install SSL in Ant Media Server domain/subdomain
* Step - 5 - Try Ultra-Low Latency Publish/Play

## Step - 1 - Download Ant Media Server

After purchasing the license, you can see Ant Media latest stable version in [Download page](https://antmedia.io/my-account/downloads/). 

## Step - 2 - Download Installation Script

Download the install_ant-media-server.sh shell script.

    wget https://raw.githubusercontent.com/ant-media/Scripts/master/install_ant-media-server.sh
    chmod 755 install_ant-media-server.sh

## Step - 3 - Install Ant Media Server

Install Ant Media Server with an install script as follows.

    sudo ./install_ant-media-server.sh [ANT_MEDIA_SERVER_INSTALLATION_FILE] 
    For example:
    sudo ./install_ant-media-server.sh ant-media-server-enterprise-1.9.0-20191127_1810.zip

## Step - 4 - Install SSL in your Ant Media Server domain

Go to the folder where Ant-Media-Server is installed. Default directory is /usr/local/antmedia
    
    cd /usr/local/antmedia

Run ./enable_ssl.sh script in AMS folder.

    sudo ./enable_ssl.sh -d {DOMAIN_NAME}

For detailed information about SSL Enable follow [this documentation](https://github.com/ant-media/Ant-Media-Server/wiki/How-to-Enable-SSL-for-Ant-Media-Server-%3F).

## Step - 4 - Try Ultra-Low Latency Publish/Play

https://your-domain-address.com:5443/WebRTCAppEE/index.html

https://your-domain-address.com:5443/WebRTCAppEE/player.html

### Sample Pages of Ant Media Server

https://test.antmedia.io:5443/WebRTCAppEE/audio_publish.html

https://test.antmedia.io:5443/WebRTCAppEE/audio_player.html

https://your-domain-address.com:5443/WebRTCAppEE/conference.html

https://your-domain-address.com:5443/WebRTCAppEE/peer.html

https://your-domain-address.com:5443/WebRTCAppEE/play.html?name=testStreaName&playOrder=webrtc

https://your-domain-address.com:5443/WebRTCAppEE/play.html?name=testStreaName&playOrder=hls
