https://github.com/ant-media/Ant-Media-Server/wiki/Publish-Live-Stream-with-RTMP
https://github.com/ant-media/Ant-Media-Server/wiki/Publish-with-RTMP-&-Play-with-WebRTC
https://github.com/ant-media/Ant-Media-Server/wiki/Try-Low-Latency-WebRTC-Live-Streaming
https://github.com/ant-media/Ant-Media-Server/wiki/WebRTC-Screen-Sharing

## Publishing Live Streams

There are many ways to publish Live Stream with RTMP to Ant Media server. Here are the some of the ways

Publish with a Desktop Software like OBS, XSplit, Wirecast, etc.
Publish with a Hardware Encoder (Teradek, Tricaster, Gosolo, etc)
Publish with a Mobile App - (Android, iOS, etc.)
For each case we are going to give an example how to publish live stream with RTMP to Ant Media Server

Please [visit](https://antmedia.io) website for more information.

### Publish with RTMP & Play with WebRTC

Developers can make their app users broadcast live video not only from their browser with WebRTC, but also from OBS, thanks to WebRTC Adapter. Let’s start with introducing OBS which stands for Open Broadcaster Software. OBS is a free open source software for video recording and live streaming. You can use either your PC’s embedded camera or externally connected one as a video source with OBS. Sound sources also can be configured with it. Ant Media Server Enterprise is fully compatible with OBS.

Let’s have a look at step by step how to use OBS for streaming:
### Step 1: Getting the OBS:

Download via its official [web page](https://obsproject.com/). It has Windows, Mac, and Linux releases.

### Step 2 : Provide Sources:
![OBS Image](https://i0.wp.com/antmedia.io/wp-content/uploads/2017/12/Screenshotfrom2017-12-2116-16-04-1024x576.jpg)

RTMP stream from OBS for WebRTC replay

By default, OBS starts to capture from your embedded camera if exists after initialized. You can add or remove video/audio source from Sources section, such as an image can be broadcasted as a video source or external microphone can be added as an audio source.

### Step 3: Configure the Ant Media Server

Contact with us from [contact form](https://antmedia.io/#contacts) in order to try Ant Media Server Enterprise Edition. Extract the Ant Media Server Enterprise zip file and start the server with start.sh command in the terminal. For detailed information please follow steps described in the [Getting Started](https://github.com/ant-media/Ant-Media-Server/wiki/Getting-Started).
```
cd /path/to/ant-media-server

./start.sh
```

After that, you need to create a live stream on Ant Media Server Enterprise Management console. You can reach it at `http://<server-address>:5080` address, then click `WebRTCAppEE` from Applications section and `New Live Stream`. The server creates a live stream with an unique ID with the format of `rtmp://<server-address>/WebRTCAppEE/325859929809451108600212`. You can copy this url with clicking clipboard icon.
 

Ant Media Server Dashboard
![Ant Media Server Dashboard](https://i0.wp.com/antmedia.io/wp-content/uploads/2018/08/webrtcAppEE.png)

### Step 4: Configure the OBS

You need to write live stream parameters to OBS in order to start broadcasting. Click `Settings` then select `Stream` tab. Split the `rtmp://<server-address>/WebRTCAppEE/325859929809451108600212` url and and write url and stream key parameters as described in the below image. Make sure that Stream ID should be written to Stream Key field, not to the url.

OBS (Open Broadcaster Software) Stream Configuration
![OBS and Ant Media Server](https://i0.wp.com/antmedia.io/wp-content/uploads/2018/08/obs_set_stream_url.png)

**If you want to decrease latency as well, you can `tune` encoder for `zerolatency` in encoder settings.**
 

### Step 5 : Start Stream and Watch 🙂

Close settings window and just click the `Start Streaming` button in the main window of OBS. You can watch WebRTC stream from either Ant Media Management console or other platforms such as VLC player with same RTMP URL.

To Play with WebRTC, go to `http://<server-address>:5080/WebRTCAppEE/player.html` and enter the stream key parameter and click "Start Playing" button.


![WebRTC Play - Ant Media Server](https://i0.wp.com/antmedia.io/wp-content/uploads/2018/08/player.png)


You can also play on Ant Media Management console which plays via HLS at about 8-10 seconds latency. A dialog will be displayed where you can watch the live stream.

![Ant Media Server Management Console ](https://i0.wp.com/antmedia.io/wp-content/uploads/2018/08/console_play.png)

In order to reduce latency in RTMP streaming, please [follow the instructions here](https://github.com/ant-media/Ant-Media-Server/wiki/How-to-Reduce-Latency-in-RTMP-to-HLS%3F)

We hope this tutorial will be helpful for you 🙂 please feel free in case you have any question, just send an email (contact at antmedia.io) or contact with us from contact page.

Ant Media Server 1.2.0+ Enterprise Edition supports adaptive low latency WebRTC streaming. 

In addition, Ant Media Server can
* Record WebRTC streams as MP4 and MKV
* Convert WebRTC streams to adaptive live HLS
* Create previews in PNG format from WebRTC streams

## Download

Firstly, you need to have Ant Media Server Enterprise Edition. If you are a personal user and just want to try,
contact with us at [antmedia.io](https://antmedia.io). We will reply back by providing Ant Media Server Enterprise Edition to try. 

If you are a professional user and need support, you can buy support at [antmedia.io](https://antmedia.io) as well

## Quick Start

*Ant Media Server 1.2.0+ runs on Linux and Mac not on Windows.* 

Let's start, we assume that you have got Enterprise Edition somehow and downloaded to your local computer 

1. Follow the instructions on [Getting Started] for installation (https://github.com/ant-media/Ant-Media-Server/wiki/Getting-Started) 

 
2. Open the browser(Chrome or Firefox) and go to the `http://localhost:5080/WebRTCAppEE`. 
    Let browser access your camera and mic unless it cannot send WebRTC Stream to the server
    
    ![Open WebRTCAppEE](https://ant-media.github.io/Ant-Media-Server/doc/images/1_Open_WebRTCAppEE_and_Let_Browser_Access_Cam_and_Mic.jpg)
    
    _WebRTCAppEE stands for WebRTCApp Enterprise Edition_
   
3. Write stream name or leave it as default and Press `Start Publishing` button. After you press the button, 
    "Publishing" blinking text should appear

    ![Press Start Publishing button](https://ant-media.github.io/Ant-Media-Server/doc/images/2_Press_Publish_Button.jpg)

4. Go to the `http://localhost:5080/WebRTCAppEE/player.html`

    ![Go to the player.html](https://ant-media.github.io/Ant-Media-Server/doc/images/3_Go_to_Play_Page.jpg)

5. Press `Start Play` button. After you press the button, webrtc stream should be started

    ![Press Start Playing Button](https://ant-media.github.io/Ant-Media-Server/doc/images/4_Press_Start_Play_Button.jpg)
    
6. Open `http://localhost:5080/WebRTCAppEE/player.html` in other tabs and Press `Start Playing` button again 
   to check how it plays and what the latency is. 
   
## Running on Remote Instances - Enable SSL For Ant Media Server Enterprise
If you are running the Ant Media Server Enterprise Edition in remote computer/instances, you may need SSL. If so, please follow the Enable SSL doc or [this blog post](https://antmedia.io/enable-ssl-on-ant-media-server/).

## Feedbacks

Please let us know your feedbacks about the latency and streaming or any other issue you have faced 
so that we can improve and let you try and use.

You can use contact form at [antmedia.io](https://antmedia.io) or `contact at antmedia dot io` e-mail to send your feedbacks

Thank you

[Ant Media](https://antmedia.io)

Seamless switch between WebRTC Screen Sharing &amp; Camera is available on both Community and Enterprise Edition. We mean by seamless is that you can switch between Screen &amp; Camera in the same session.<img src="https://antmedia.io/wp-content/uploads/2018/10/screen-sharing.png" alt="WebRTC Screen Sharing" width="912" height="550" class="aligncenter wp-image-5203 size-full" />

<h2>Try WebRTC Screen Sharing</h2>
Firstly, just let me tell how to try it. After that I will give some information about JavaScript API and chrome extension.
<ol>
 	<li> Install Ant Media Server to your server in the cloud with <a href="https://github.com/ant-media/Ant-Media-Server/wiki/Getting-Started#installation">Getting Started</a>. In order to download community edition, visit <a href="https://antmedia.io">main page</a> or if you want to try Enterprise edition,<a href="https://antmedia.io/#contact"> keep in touch.</a></li>
 	<li> Go to WebRTC publishing web page which is https://FQDN:5443/WebRTCApp (Community E. ) or https://FQDN:5443/WebRTCAppEE (Enterprise E.). By the way,  you need to assign a domain to your server and <a href="https://antmedia.io/enable-ssl-on-ant-media-server/">install SSL. </a>Otherwise, chrome does not let you access the camera or screen.
<ul></ul>
</li>
 	<li>Install Chrome Extension by clicking on the link or directly from <a href="https://chrome.google.com/webstore/detail/ant-media-server-screen-s/jaefaokkgpkkjijgddghhcncipkebpnb">Chrome WebStore</a>. Luckily, source code of the extension is also available on <a href="https://github.com/ant-media/Chrome-Screen-Capture-Extension">github</a>.

<img src="https://antmedia.io/wp-content/uploads/2018/10/Screen-Shot-2018-10-15-at-16.53.44-1024x621.png" alt="Install WebRTC Screen Sharing Extension" width="750" height="455" class="aligncenter wp-image-5205 size-large" /></li>
 	<li> Return back to WebRTC Publish page and click Screen Share Checkbox

<img src="https://antmedia.io/wp-content/uploads/2018/10/Screen-Shot-2018-10-15-at-16.46.33-1024x648.png" alt="Share screen with extension" width="750" height="475" class="aligncenter wp-image-5204 size-large" /></li>
 	<li>Screen is going to be shared on the video element

<img src="https://antmedia.io/wp-content/uploads/2018/10/Screen-Shot-2018-10-15-at-16.46.51-1024x648.png" alt="WebRTC Screen Sharing" width="750" height="475" class="aligncenter wp-image-5207 size-large" /></li>
 	<li>Click "Start Publishing" and also check/uncheck "Screen Share" box while publishing in the same session. MP4 file or HLS stream will record the screen or your camera according to your preference. You can watch the stream live on web panel via HLS.</li>
</ol>
<h2>Implementing WebRTC Screen Sharing</h2>
We just add some simple functions to js/webrtc_adaptor.js file to seamless switch between screen sharing and camera. You can take a look at the source code of <a href="https://github.com/ant-media/WebRTCApp/blob/master/src/main/webapp/index.html">WebRTCApp/index.html</a>  to see the full implementation. Meanwhile, let me give some highlights about JavaScript API.
<ul>
 	<li>Firstly, There is a new callback with "screen_share_extension_available". If callback function is called with this parameter, it means that <a href="https://chrome.google.com/webstore/detail/ant-media-server-screen-s/jaefaokkgpkkjijgddghhcncipkebpnb">Ant Media Server Screen Share extension</a> is ready to use in the Chrome.</li>
</ul>

```javascript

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

```

<ul>
 	<li>Secondly, if extension is available in the Chrome, you only need to call "webRTCAdaptor.switchDesktopCapture(streamId);" function to switch the Screen Sharing
<blockquote>webRTCAdaptor.switchDesktopCapture(streamId);</blockquote>
</li>
 	<li>Lastly, to switch back to camera,  just again call to "webRTCAdaptor.switchVideoCapture(streamId);" function.
<blockquote>webRTCAdaptor.switchVideoCapture(streamId);</blockquote>
</li>
</ul>
Finally, that's all. I hope this blog post will help some guys. You can use this feature on your project.

If you have any question, please <a href="https://antmedia.io/#contact">keep in touch.</a>