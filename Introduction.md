

# Introduction

Not:Quick Start başlığını sildim. Onu başka bir yerde yayınlarız.

Welcome to the Ant Media Server guidelines. Ant Media Server is a software that can stream live and vod videos. It supports adaptive streaming on the fly and records live videos in several formats like HLS, MP4, etc. The most competitive feature of Ant Media Server is that it support Ultra Low Latency Streaming with 0.5 seconds latency for one-to-many broadcasting

This document contains information about the features provided b the Ant Media platform.

To give an overview of the Ant Media, features can be summarized as follows:

* Receive live streams in RTMP, RTSP and WebRTC
* Records live streams in MP4, FLV, HLS and Dash Formats
* Transcodes live streams into lower resolutions on the fly for adaptive streaming
* Play live streams with RTMP, RTSP, WebRTC, HLS and Dash Formats

## Download / Installation

### Community vs. Enterprise Edition
![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/community_vs_enterprise.png)

Not: Community vs. Enterprise Edition Bu başlığın bu seviyedemi olması gerekiyor?

## Standalone Installation
### Linux (Ubuntu)

#### 1. Download Ant Media Server 
Download and save the Ant Media Server Community/Enterprise Edition from http://antmedia.io to your disk.
Ant Media Server is being tested on ubuntu 14.04 and 16.04 versions on CI. 

#### 2. Open Terminal and Go to Directory

Open a terminal and go to the directory where you have downloaded Ant Media Server Zip file

```
cd path/to/where/ant-media-server....zip
```

#### 3. Download Installation Script
Download the `install_ant-media-server.sh` shell script 

```
wget https://raw.githubusercontent.com/ant-media/Scripts/master/install_ant-media-server.sh
chmod 755 install_ant-media-server.sh
```

#### 4. Run the Installation Script

  ##### 4.1 Update over Older Version 
  You need to add "true" to the end of the command line if you want to keep your settings from previous installation.
  ```
  sudo ./install_ant-media-server.sh [ANT_MEDIA_SERVER_INSTALLATION_FILE] true
  ```

  ##### 4.2. Fresh Installation
  For a clean new installation:
  ```
  sudo ./install_ant-media-server.sh [ANT_MEDIA_SERVER_INSTALLATION_FILE] 
  ```

#### 5. Control the Service

You can check the service if it is running
```
sudo service antmedia status
```

You can stop/start the service anytime you want 
```
sudo service antmedia stop
sudo service antmedia start
```

#### 6. Accessing Web panel 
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
-----

## Licenses

Ant Media supports students, academics, and communities with Student Discount promotion. Just send an email from your “.edu” accounts to contact[at]antmedia[dot]io indicating use of Ant Media Server for educational purposes. This program includes both students and academic staff. If you’re a member of Meetup organization or software technology community, send an e-mail to contact[at]antmedia[dot]io. You can use your one-year license free of charge after your belonging has been approved.

## Architectural Overview
## Supported Environments
## Third-party Tools/Libaries
## Extensions / Plugins

### WebRTC Screen Sharing

Seamless switch between WebRTC Screen Sharing & Camera is available on both Community and Enterprise Edition. We mean by seamless is that you can switch between Screen & Camera in the same session.

**Try WebRTC Screen Sharing**

Firstly, just let me tell how to try it. After that I will give some information about JavaScript API and chrome extension.

1. Install Ant Media Server to your server in the cloud with Getting Started. In order to download community edition, visit main page or if you want to try Enterprise edition, keep in touch.
2. Go to WebRTC publishing web page which is https://FQDN:5443/WebRTCApp (Community E. ) or https://FQDN:5443/WebRTCAppEE (Enterprise E.). By the way,  you need to assign a domain to your server and install SSL. Otherwise, chrome does not let you access the camera or screen.
3. Install Chrome Extension by clicking on the link or directly from Chrome WebStore. Luckily, source code of the extension is also available on github.
4. Return back to WebRTC Publish page and click Screen Share Checkbox
5. Screen is going to be shared on the video element
6. Click “Start Publishing” and also check/uncheck “Screen Share” box while publishing in the same session. MP4 file or HLS stream will record the screen or your camera according to your preference. You can watch the stream live on web panel via HLS.

**Implementing WebRTC Screen Sharing**

We just add some simple functions to js/webrtc_adaptor.js file to seamless switch between screen sharing and camera. You can take a look at the source code of WebRTCApp/index.html  to see the full implementation. Meanwhile, let me give some highlights about JavaScript API.

* Firstly, There is a new callback with “screen_share_extension_available”. If callback function is called with this parameter, it means that Ant Media Server Screen Share extension is ready to use in the Chrome.

    var webRTCAdaptor = new WebRTCAdaptor({
    websocket_url : websocketURL,
    mediaConstraints : mediaConstraints,
    peerconnection_config : pc_config,
    sdp_constraints : sdpConstraints,
    localVideoId : "localVideo",
    debug:true,
    callback : function(info, description) {
         if (info == "initialized") {
        console.log("initialized");

         } else if (info == "publish_started") {
        //stream is being published
        console.log("publish started");
         } else if (info == "publish_finished") {
        //stream is being finished
        console.log("publish finished");
         }
         else if (info == "screen_share_extension_available") {
        console.log("screen share extension available");
          }
          else if (info == "closed") {
          //console.log("Connection closed");
          if (typeof description != "undefined") {
            console.log("Connecton closed: " + JSON.stringify(description));
          }
          }
          },
         callbackError : function(error, message) {
        //some of the possible errors, NotFoundError, SecurityError,PermissionDeniedError
         console.log("error callback: " +  JSON.stringify(error));
          }
         });

* Secondly, if extension is available in the Chrome, you only need to call “webRTCAdaptor.switchDesktopCapture(streamId);” function to switch the Screen Sharing

webRTCAdaptor.switchDesktopCapture(streamId);

* Lastly, to switch back to camera,  just again call to “webRTCAdaptor.switchVideoCapture(streamId);” function.

webRTCAdaptor.switchVideoCapture(streamId);
Finally, that’s all. I hope this blog post will help some guys. You can use this feature on your project.

If you have any question, please keep in touch.


