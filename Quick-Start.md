Quick start guide lets you set up Ant Media Server Enterprise and try Ultra-Low Latency Streaming in a few mins.
The installation procedure for Ant Media Server Community and Enterprise Editions are same so that you can install community edition by following this instructions as well.   

## Get Started
There are 2 options to start an Ant Media Server.
1. Install to your local ubuntu box(localhost)
2. Install to a remote server with Public IP Address

> Quick launch ready Ant Media Server in [AWS](https://aws.amazon.com/marketplace/search/results?x=0&y=0&searchTerms=Ant+Media+Server&page=1&ref_=nav_search_box) or [Azure](https://azuremarketplace.microsoft.com/en-us/marketplace/apps?search=Ant%20Media%20Server&page=1)

### 1. Download Ant Media Server
You can download Ant Media Server Enterprise at [antmedia.io](https://antmedia.io). 
If you want to try Community Edition, you can download at [github.com](https://github.com/ant-media/Ant-Media-Server)
After the download, you will have a compressed file that contains the Ant Media Server. 

### 2. Install Ant Media Server

Open a terminal and go to the directory where you download the Ant Media Server.
````
cd /path/to/where/ant-media-server/is/downloaded
````
Get the `install_ant-media-server.sh` script.
```
wget https://raw.githubusercontent.com/ant-media/Scripts/master/install_ant-media-server.sh 
chmod 755 install_ant-media-server.sh
```
Install Ant Media Server(AMS) as follows. 
```
sudo ./install_ant-media-server.sh [ANT_MEDIA_SERVER_DOWNLOADED_FILE] 
```
Please don't forget to replace `[ANT_MEDIA_SERVER_INSTALLATION_FILE]` above with the downloaded file at step 1. 
For example:
```
sudo ./install_ant-media-server.sh ant-media-server-enterprise-1.9.0-20191127_1810.zip
```

### 3. Install SSL for your Ant Media Server
> If you're installing on your localhost, you can skip this step. 

Before proceeding, please make sure that your server instance has Public IP address and a domain is assigned to your instance's Public IP address. 
 
Go to the folder where Ant Media Server is installed. Default directory is `/usr/local/antmedia`
````
    
cd /usr/local/antmedia
````
Run `./enable_ssl.sh` script in AMS folder.

    sudo ./enable_ssl.sh -d {DOMAIN_NAME}

For detailed information about SSL Enable follow [this documentation](https://github.com/ant-media/Ant-Media-Server/wiki/How-to-Enable-SSL-for-Ant-Media-Server-%3F).

### Step - 3 - Try Ultra-Low Latency Publish/Play

In WebRTC -> WebRTC tech. you can access average 0.5 seconds latency. This means very close to real-time. 

WebRTC Publish page:
https://your-domain-address.com:5443/WebRTCAppEE/index.html

WebRTC Play page:
https://your-domain-address.com:5443/WebRTCAppEE/player.html

![](https://i1.wp.com/antmedia.io/wp-content/uploads/2018/04/webrtc_low_latency.jpeg)

> Note: Don't forget that the stream names on the publish and play pages should be the same.

**Conclusion:**

This quick start, not detailed documentation. It's basics of how to try Ultra-Low Latency in Ant Media Server. If you have any problem, don't be hesitate to [contact us](https://antmedia.io/#contact).  