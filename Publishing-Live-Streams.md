## Publishing Live Streams

There are many ways to publish Live Stream with RTMP to Ant Media server. Here are the some of the ways:

* Publish with a Desktop Software like OBS, XSplit, Wirecast, etc.
* Publish with a Hardware Encoder (Teradek, Tricaster, Gosolo, etc)
* Publish with a Mobile App - (Android, iOS, etc.)

For each case we are going to give an example how to publish live stream with RTMP to Ant Media Server.

Please [visit](https://antmedia.io) website for more information.

### Publish with RTMP & Play with WebRTC

Developers can make their app users broadcast live video not only from their browser with WebRTC, but also from OBS, thanks to WebRTC Adapter. Let’s start with introducing OBS which stands for Open Broadcaster Software. OBS is a free open source software for video recording and live streaming. You can use either your PC’s embedded camera or externally connected one as a video source with OBS. Sound sources also can be configured with it. Ant Media Server Enterprise is fully compatible with OBS.

Let’s have a look at step by step how to use OBS for streaming:

### Step 1: Getting the OBS:

Download via its official [web page](https://obsproject.com/). It has Windows, Mac, and Linux releases.

### Step 2 : Provide Sources:
By default, OBS starts to capture from your embedded camera if exists after initialized. You can add or remove video/audio source from Sources section, such as an image can be broadcasted as a video source or external microphone can be added as an audio source.

![OBS Image](https://i0.wp.com/antmedia.io/wp-content/uploads/2017/12/Screenshotfrom2017-12-2116-16-04-1024x576.jpg)

RTMP stream from OBS for WebRTC replay

### Step 3: Configure the OBS

You need to write live stream parameters to OBS in order to start broadcasting. Click `Settings` then select `Stream` tab. Split the `rtmp://<server-address>/WebRTCAppEE/325859929809451108600212` url and and write url and stream key parameters as described in the below image. Make sure that Stream ID should be written to Stream Key field, not to the url.

![OBS and Ant Media Server](https://i0.wp.com/antmedia.io/wp-content/uploads/2018/08/obs_set_stream_url.png)
OBS (Open Broadcaster Software) Stream Configuration

_If you want to decrease latency as well, you can `tune` encoder for `zerolatency` in encoder settings._
 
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