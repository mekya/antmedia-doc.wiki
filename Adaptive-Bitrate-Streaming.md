Adaptive bitrate streaming(aka. dynamic adaptive streaming, multi-bitrate streaming) allows you to deliver the optimum video quality according to the network bandwidth between you and media server. This enables users can play the videos smoothly regardless of their internet connection speed or device.

## Why to Use Adaptive Bitrate?

More people are getting connected to the internet and more videos are being watched on each day. In other words, each of us watching more videos on each day.

But there may be an issue about watching video on internet because internet connection speeds usually does not let watching videos in high quality so that player needs buffering and this make you to wait while watching video.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/buffering.jpg)

In order to give better user experience,  service providers create lower resolutions of the videos to make people watch videos seamlessly even if their network condition is not good enough to watch HD videos. So that you do not wait player to buffer in adaptive streaming.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/AP658325161480_131.jpg)

## Adaptive Bitrate on the Fly
Lowering the resolutions of videos for recorded streams is not a big deal. However, doing the same job for live streams on the fly is not as easy as recorded streams. Nevertheless, Ant Media Server supports adaptive bitrate streaming in Enterprise Edition and live streams can be played with WebRTC and HLS(Http Live Streaming).

![HLS Adaptive Streaming Schema](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/HLSsegmentedvideodelivery.png)

## How WebRTC and HLS Adaptive Streaming Works?
Ant Media Server supports adaptive streaming in both WebRTC and HLS formats. On the other hand, there is a _slight difference between WebRTC and HLS adaptive streaming_. In WebRTC, Ant Media Server measures the player's bandwidth and selects the optimum quality according to the player's bandwidth. On the contrary, in HLS, player measures the its bandwidth and fetches the optimum quality from the server.    

## How to enable Adaptive Bitrate?

### 1. Web Panel
* `App > Settings > Adaptive Bitrate`

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/abssettings_2.png)

## TODO: Görselde bu kadar çok adaptive bitrate eklemeyelim. Bunu görenler direk bu kadar eklerler sonra çok 
## CPU tüketir derler. Bir veya iki tane ekleyelim. Bir yerede adaptive bitrate çok kaynak tüketen bir işlem 
## olduğunu söyleyip GPU önerelim ve GPU kurulum dökümanına Quick link vereim
Quick link şöyle veriyorum. 
> Quick Link: [Learn How to Enable GPU for Ant Media Server](GPU)  

The configuration above will create videos at 1080p, 720p and 360p resolutions if the incoming stream’S resolution is higher than 1080p. If the incoming stream's resolution is 480p, then 480p and 360p versions of the stream will be created on the fly.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/iosmediacaptureresolutions.png)

### 2. Configuration file

## TODO: Biraz burada açıklamalar yapsak. Şu dosyayı açın, şunu özelliği ekleyin, şöyle yapın gibi kısa kısa cümleler anlamayı kolaylaştırır. 

* `vim {INSTALL_DIR}/webapps/{APP_NAME}/WEB-INF/red5-web.properties`
`settings.encoderSettingsString=360,800000,64000,240,500000,32000` Resolution height,Video bitrate per second, Audio bitrate per second

360,800000,64000 > Resolution height,Video bitrate per second, Audio bitrate per second
240,500000,32000 > Resolution height,Video bitrate per second, Audio bitrate per second

############################################################################################################

## TODO: sanırım aşağısı silinecek?

- What is Adaptive Bitrate Streaming?
Terminology: Multibitrate, Adaptive bitrate, dynamic streaming

- Why to Use Adaptive bitrate?
- How to use Adaptive bitrate?
   - Web panel `App > Settings > Adaptive Bitrate`
   - Configuration file `{INSTALL_DIR}/webapps/{APP_NAME}/WEB-INF/red5-web.properties`
        `settings.encoderSettingsString=360,800000,64000,240,500000,32000`


- HLS Adaptive Streaming, WebRTC Adaptive Streaming