# What is Adaptive Bit-rate Streaming?

Adaptive bit-rate streaming allows you to deliver the perfect quality to your viewers.  This ensures that most any viewer will be able to load the stream regardless of their internet connection speed or device.

The video player analyzes the viewer's device and connection and automatically chooses the appropriate quality with no intervention from the viewer required.

# Why to Use Adaptive Bit-rate?

More people are getting connected to the internet and more videos are being watched on each day. In other words, each of us watching more videos on each day and according to Cisco, video watching times will become fourfold by 2020.

But there may be an issue about watching video on internet because internet connection speeds usually does not let watching videos in high quality so that player needs buffering and this make you to wait while watching video.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/buffering.jpg)

In order to give better user experience,  service providers create lower resolutions of the videos to make people watch videos seamlessly even if their network condition is not good enough to watch HD videos. This is called adaptive streaming or adaptive bitrate streaming or dynamic adaptive streaming. So that you do not wait player to buffer.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/AP658325161480_131.jpg)

Lowering the resolutions of videos for recorded streams is not a big deal. However, doing the same job for live streams on the fly is not as easy as recorded streams. Nevertheless, Ant Media Server supports adaptive bitrate streaming in Enterprise Edition and live streams can be played with HLS(Http Live Streaming).

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/HLSsegmentedvideodelivery.png)

Lastly, we know that this feature makes some enterprises interested because this kind of service generally costs much and Ant Media Server provides cost-effective solutions for enterprises

# How it works?

AMS continuously measure the bitratevalue between AMS and player. According to the measured bitrate value, AMS publish the stream to the player with the most suitable setting that is added from the Management Panel.

# How to use Adaptive Bit-rate?

## Web Panel
* `App > Settings > Adaptive Bitrate`

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/abssettings_2.png)

The configuration above will create videos at 1080p, 720p and 360p resolutions if the video’s resolution is higher than 1080p. If there will be a live stream with a 480p resolution, then 480p and 360p versions of this video will be created on the fly.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/iosmediacaptureresolutions.png)

## Configuration file
* `vim {INSTALL_DIR}/webapps/{APP_NAME}/WEB-INF/red5-web.properties`
`settings.encoderSettingsString=360,800000,64000,240,500000,32000` Resolution height,Video bitrate per second, Audio bitrate per second

############################################################################################################

- What is Adaptive Bitrate Streaming?
Terminology: Multibitrate, Adaptive bitrate, dynamic streaming

- Why to Use Adaptive bitrate?
- How to use Adaptive bitrate?
   - Web panel `App > Settings > Adaptive Bitrate`
   - Configuration file `{INSTALL_DIR}/webapps/{APP_NAME}/WEB-INF/red5-web.properties`
        `settings.encoderSettingsString=360,800000,64000,240,500000,32000`


360,800000,64000 > Resolution height,Video bit-rate per second, Audio bit-rate per second
240,500000,32000 > Resolution height,Video bit-rate per second, Audio bit-rate per second

- HLS Adaptive Streaming, WebRTC Adaptive Streaming