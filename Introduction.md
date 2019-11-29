

# Introduction

Ant Media Server is a software that can stream live and VoD streams. It supports scalable, adaptive streaming on the fly and records live videos in several formats like HLS, MP4, etc. The most competitive feature of Ant Media Server is having Ultra Low Latency Streaming with 0.5 seconds latency for one-to-many broadcasting.


To give an overview of the Ant Media, features can be summarized as follows:

* Ultra Low Latency Adaptive One to Many WebRTC Live Streaming in Enterprise Edition
* Adaptive Bitrate for Live Streams (WebRTC, MP4, HLS) in Enterprise Edition
* SFU in One to Many WebRTC Streams in Enterprise Edition
* Live Stream Publishing with RTMP and WebRTC
* WebRTC to RTMP Adapter
* IP Camera Support
* Recording Live Streams (MP4 and HLS)
* Restream to Social Media Simultaneously(Facebook and Youtube in Enterprise Edition)
* One-Time Token Control in Enterprise Edition
* Object Detection in Enterprise Edition

## Community Edition & Enterprise Edition
Ant Media Server has two versions. One of them is the Community Edition(Free) and the other one is Enterprise Edition. Community Edition is available to [download on Github.](https://github.com/ant-media/Ant-Media-Server)
Enterprise Edition can be purchased [on antmedia.io](https://antmedia.io) 

[Compare Community and Enterprise Edition](Community-Edition-vs-Enterprise-Edition)

## Installation


### Standalone Installation
#### Linux (Ubuntu)

##### 1. Download Ant Media Server 
Download and save the Ant Media Server Community/Enterprise Edition from http://antmedia.io to your disk.
Ant Media Server is being tested on ubuntu 14.04 and 16.04 versions on CI. 

##### 2. Open Terminal and Go to Directory

Open a terminal and go to the directory where you have downloaded Ant Media Server Zip file.

```
cd path/to/where/ant-media-server....zip
```

##### 3. Download Installation Script
Download the `install_ant-media-server.sh` shell script 

```
wget https://raw.githubusercontent.com/ant-media/Scripts/master/install_ant-media-server.sh
chmod 755 install_ant-media-server.sh
```

##### 4. Run the Installation Script

  ###### Update over Older Version 
  You need to add "true" to the end of the command line if you want to keep your settings from previous installation.
  ```
  sudo ./install_ant-media-server.sh [ANT_MEDIA_SERVER_INSTALLATION_FILE] true
  ```

  ###### Fresh Installation
  For a clean new installation:
  ```
  sudo ./install_ant-media-server.sh [ANT_MEDIA_SERVER_INSTALLATION_FILE] 
  ```

##### 5. Control the Service

You can check the service if it is running.
```
sudo service antmedia status
```

You can stop/start the service anytime you want.
```
sudo service antmedia stop
sudo service antmedia start
```

##### 6. Accessing Web panel 
Open your browser and type `http://SERVER_IP_ADDRESS:5080` to go to the web panel. If you're having difficulty in accessing the web panel, there may be a **firewall** that blocks accessing the 5080 port. 



### Docker Installation

* First of all we create a text file with name of Dockerfile as follows:

```
FROM ubuntu:16.04

ARG AntMediaServer

RUN apt-get update
RUN apt-get install -y libx11-dev
RUN apt-get install -y wget

ADD ./${AntMediaServer} /home

RUN cd home \
    && pwd \
    && wget https://raw.githubusercontent.com/ant-media/Scripts/master/install_ant-media-server.sh \
    && chmod 755 install_ant-media-server.sh

RUN cd home \
    && pwd \
    && ./install_ant-media-server.sh ${AntMediaServer}

ENTRYPOINT service antmedia restart && bash
```


* Download or save Ant Media Server ZIP file in the same directory with Dockerfile. Then run the docker build command from command line
```
docker build --network=host -t <image_tag> --build-arg AntMediaServer=<Replace_With_Ant_Media_Server_Zip_File> .
```

* Now we have a docker container with Ant Media Server. Lets run it.
```
docker run --privileged=true -it <container_name>
```

### Cluster Installation
Cluster installation is a advance topic. Please visit this link to learn Cluster Installation.

## Server Ports
In order to server run properly you need to open some network ports. Here are the ports server uses.

* TCP:1935 (RTMP)
* TCP:5080 (HTTP)
* TCP:5443 (HTTPS)
* UDP:5000-65000 (WebRTC)
* TCP:5000-65000 (You need to open this range in only cluster mode for internal network. It should not be open to public.)

### Forward Default http(80), https(443) Ports to 5080 and 5443
Generally, port forwarding is used to forward default ports to the server's ports in order to have ease of use. For instance let's forward 80 to 5080, just type the command below.
```
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 5080
sudo iptables -t nat -A PREROUTING -p tcp --dport 443 -j REDIRECT --to-port 5443
```
After running the command above, the request goes to 80, 443 is being forwarded to 5080, 5443 consecutively.

### List and Delete Current Port Forwardings
To List port forwarding run the command below.
```
sudo iptables -t nat --line-numbers -L
```
To delete a port forwarding run the command below.
```
iptables -t nat -D PREROUTING [LINE_NUMBER_IN_PREVIOUS_COMMAND]
```
### Make Port Forwarding Persistent
If you want the server to reload port forwarding after reboot, we need to install iptables-persistent package and save rules like below.

```
sudo apt-get install iptables-persistent
```

Above command will install iptables-persistent package, after that just run the command below every time you make a change and want it to be persistent.

```
sudo sh -c "iptables-save > /etc/iptables/rules.v4"
```

## Licenses

Ant Media Server has basically two types of licenses. First one is the free for Ant Media Server Community Edition.  Second one is the paid license for Ant Media Server Enterprise Edition. Paid license is per instance. Paid license options are hourly, monthly, annually and perpetual. You can get monthly, annually and perpetual license from antmedia.io and you can use hourly license from Marketplaces such as AWS Marketplace, Azure Marketplace, etc. 

If you need to install cluster, please contact with Sales. Because you can catch some discount advantages according to the scale of your cluster. 

Ant Media also provides free Enterprise Licenses for the students, academics, communities and early stage startup companies. To get advantage of this opportunity, just send an email (if possible from your institution, company or community e-mail address) by indicating use of Ant Media Server. You can use your one-year license free of charge after your belonging has been approved.

## Architectural Overview

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/Simple_Architecture.png)

## Supported Environments
Ant Media Server runs on Linux(Ubuntu) and MacOS operating systems and it supports only x64 architecture. 
Ubuntu 16.04 is officially supported and auxiliary scripts are provided for Ubuntu 16.04. In addition, It's known that Ant Media Server is used on Centos, SUSE from the community.

## Extensions
### Object Recognition with TensorFlow
Ant Media Server can use trained deep learning model to recognize objects in the live streams.
This is a CPU intensive process so if you enable this feature, server's CPU consumption will increase. 

Meanwhile, users can use any deep models to execute for the live streams on the fly.  


## Community
There is a user community available in google group. You can join the google group, ask or answer questions:
  
https://groups.google.com/forum/#!forum/ant-media-server

You can also ask your questions at StackOverflow with the `ant-media-server` tag.

