Ant Media Server provides a WebSocket interface in publishing and playing WebRTC streams. In this document, 
we will show both how to publish and play WebRTC streams by using JavaScript SDK. Also, you will see JavaScript Error Callbacks.

## How to Publish WebRTC stream with JavaScript SDK
Let's see how to make it step by step.

1. Load the below scripts in head element of the html file
```html
<head>
...
<script src="https://webrtc.github.io/adapter/adapter-latest.js"></script>
<script src="js/webrtc_adaptor.js" ></script>
...
</head>
```

2. Create local video element somewhere in the body tag
```html
<video id="localVideo" autoplay muted controls playsinline></video>
```


3. Initialize the `WebRTCAdaptor` object in the script tag

```javascript
	var pc_config = null;

	var sdpConstraints = {
		OfferToReceiveAudio : false,
		OfferToReceiveVideo : false

	};
	var mediaConstraints = {
		video : true,
		audio : true
	};

	var webRTCAdaptor = new WebRTCAdaptor({
		websocket_url : websocketURL,
		mediaConstraints : mediaConstraints,
		peerconnection_config : pc_config,
		sdp_constraints : sdpConstraints,
		localVideoId : "localVideo",
		debug:true,
		callback : function(info, obj) {
			if (info == "initialized") {
				console.log("initialized");
				start_publish_button.disabled = false;
				stop_publish_button.disabled = true;
			} else if (info == "publish_started") {
	//stream is being published
	console.log("publish started");
	start_publish_button.disabled = true;
	stop_publish_button.disabled = false;
	startAnimation();
} else if (info == "publish_finished") {
//stream is being finished
console.log("publish finished");
start_publish_button.disabled = false;
stop_publish_button.disabled = true;
}
else if (info == "screen_share_extension_available") {
	screen_share_checkbox.disabled = false;
	console.log("screen share extension available");
	install_extension_link.style.display = "none";
}
else if (info == "screen_share_stopped") {
	console.log("screen share stopped");
}
else if (info == "closed") {
//console.log("Connection closed");
if (typeof obj != "undefined") {
	console.log("Connecton closed: " + JSON.stringify(obj));
}
}
else if (info == "pong") {
//ping/pong message are sent to and received from server to make the connection alive all the time
//It's especially useful when load balancer or firewalls close the websocket connection due to inactivity
}
else if (info == "refreshConnection") {
	startPublishing();
}
else if (info == "updated_stats") {
//obj is the PeerStats which has fields
//averageOutgoingBitrate - kbits/sec
//currentOutgoingBitrate - kbits/sec
console.log("Average outgoing bitrate " + obj.averageOutgoingBitrate + " kbits/sec"
	+ " Current outgoing bitrate: " + obj.currentOutgoingBitrate + " kbits/sec");

}
},
callbackError : function(error, message) {
//some of the possible errors, NotFoundError, SecurityError,PermissionDeniedError

console.log("error callback: " +  JSON.stringify(error));
var errorMessage = JSON.stringify(error);
if (typeof message != "undefined") {
	errorMessage = message;
}
var errorMessage = JSON.stringify(error);
if (error.indexOf("NotFoundError") != -1) {
	errorMessage = "Camera or Mic are not found or not allowed in your device";
}
else if (error.indexOf("NotReadableError") != -1 || error.indexOf("TrackStartError") != -1) {
	errorMessage = "Camera or Mic is being used by some other process that does not let read the devices";
}
else if(error.indexOf("OverconstrainedError") != -1 || error.indexOf("ConstraintNotSatisfiedError") != -1) {
	errorMessage = "There is no device found that fits your video and audio constraints. You may change video and audio constraints"
}
else if (error.indexOf("NotAllowedError") != -1 || error.indexOf("PermissionDeniedError") != -1) {
	errorMessage = "You are not allowed to access camera and mic.";
}
else if (error.indexOf("TypeError") != -1) {
	errorMessage = "Video/Audio is required";
}

alert(errorMessage);
}
});
```

4. Call `publish(streamName)` to Start Publishing


In order to publish the WebRTC stream to Ant Media Server, WebRTCAdaptor's `publish(streamName)` function should be called. 
You can choose the call this function in *success callback function* when the info parameter is having value "initialized" 

```javascript
 if (info == "initialized")  
 {  
  // it is called with this parameter when it connects to                            
  // Ant Media Server and everything is ok 
  console.log("initialized");
  webRTCAdaptor.publish("stream1");
 }
```
5. Call `stop()` to Stop Publishing

You may want to stop publishing anytime by calling stop function of WebRTCAdaptor

```javascript
webRTCAdaptor.stop()
```

#### Sample
Please take a look at the https://test.antmedia.io:5443/WebRTCAppEE/index.html file in order to see How JavaScript SDK can be used for publishing a stream

## How to Play WebRTC stream with JavaScript SDK

1. Load the below scripts in head element of the html file
```html
<head>
...
<script src="https://webrtc.github.io/adapter/adapter-latest.js"></script>
<script src="js/webrtc_adaptor.js" ></script>
...
</head>
```

2. Create remote video element somewhere in the body tag
```html
<video id="remoteVideo" autoplay="" controls="" playsinline=""></video>
```


3. Initialize the `WebRTCAdaptor` object like below in script tag
```javascript
	var pc_config = null;

	var sdpConstraints = {
		OfferToReceiveAudio : true,
		OfferToReceiveVideo : true

	};
	var mediaConstraints = {
		video : false,
		audio : false
	};
	
	var appName = location.pathname.substring(0, location.pathname.lastIndexOf("/")+1);
	var path =  location.hostname + ":" + location.port + appName + "websocket";
	var websocketURL =  "ws://" + path;
	
	if (location.protocol.startsWith("https")) {
		websocketURL = "wss://" + path;
	}

	var webRTCAdaptor = new WebRTCAdaptor({
		websocket_url : websocketURL,
		mediaConstraints : mediaConstraints,
		peerconnection_config : pc_config,
		sdp_constraints : sdpConstraints,
		remoteVideoId : "remoteVideo",
		isPlayMode : true,
		debug : true,
		callback : function(info, obj) {
			if (info == "initialized") {
				console.log("initialized");
				start_play_button.disabled = false;
				stop_play_button.disabled = true;
			} else if (info == "play_started") {
				//joined the stream
				console.log("play started");
				start_play_button.disabled = true;
				stop_play_button.disabled = false;

			} else if (info == "play_finished") {
				//leaved the stream
				console.log("play finished");
				start_play_button.disabled = false;
				stop_play_button.disabled = true;
			} else if (info == "closed") {
				//console.log("Connection closed");
				if (typeof obj != "undefined") {
					console.log("Connecton closed: "
							+ JSON.stringify(obj));
				}
			}
			else if (info == "updated_stats") {
				//obj is the PeerStats which has fields
				 //averageIncomingBitrate - kbits/sec
				//currentIncomingBitrate - kbits/sec
				//packetsLost - total number of packet lost
				//fractionLost - fraction of packet lost
				console.log("Average incoming kbits/sec: " + obj.averageIncomingBitrate 
						+ " Current incoming kbits/sec: " + obj.currentIncomingBitrate
						+ " packetLost: " + obj.packetsLost 
						+ " fractionLost: " + obj.fractionLost);
				 
			}
		},
		callbackError : function(error) {
			//some of the possible errors, NotFoundError, SecurityError,PermissionDeniedError

			console.log("error callback: " + JSON.stringify(error));
			alert(JSON.stringify(error));
		}
	});
```  
4. Call `play(streamName)` to Start Playing


In order to play the WebRTC stream to Ant Media Server, WebRTCAdaptor's `play(streamName)` function should be called. 

You can choose the call this function in *success callback function* when the info parameter is having value "initialized" 

```javascript
 if (info == "initialized")  
 {  
  // it is called with this parameter when it connects to                            
  // Ant Media Server and everything is ok 
console.log("initialized");
start_play_button.disabled = false;
stop_play_button.disabled = true;
 }
```

5. Call `stop()` to Stop Playing

You may want to stop play anytime by calling stop function of WebRTCAdaptor

```javascript
webRTCAdaptor.stop()
```

This documentation is for developers who need to callbacks and their descriptions for WebRTC operations.

#### Sample
Please take a look at the https://test.antmedia.io:5443/WebRTCAppEE/player.html file in order to see How JavaScript SDK can be used for playing a stream

## WebRTC JavaScript Error Callbacks 

  * **`WebSocketNotSupported`**: WebSocket connection is not supported for environment or connection is not in the correct state.

  * **`AbortError`**: Although the user and operating system both granted access to the hardware device, and no hardware issues occurred that would cause a NotReadableError, some problems occurred which prevented the device from being used.

 * **`NotAllowedError`**: The user has specified that the current browsing instance is not permitted access to the device, or the user has denied access for the current session, or the user has denied all access to user media devices globally.

 * **`NotFoundError`**: No media tracks of the type specified were found that satisfy the given constraints.

 * **`OverconstrainedError`**: The specified constraints resulted in no candidate devices which met the criteria requested. The error is an object of type OverconstrainedError and has a constraint property whose string value is the name of a constraint which was impossible to meet, and a message property containing a human-readable string explaining the problem.

 * **`SecurityError`**: User media support is disabled on the Document on which getUserMedia() was called. The mechanism by which user media support is enabled and disabled is left up to the individual user agent.

 * **`AudioAlreadyActive`**: If there is audio it calls callbackError with "AudioAlreadyActive.

 * **`Camera or Mic is being used by some other process that does not let read the devices`**: Error definition it is sent when media devices are used by another application.

 * **`VideoAlreadyActive`**: If there is video it calls callbackError with "VideoAlreadyActive.

 * **`NotSupportedError`**: Error definition it is sent when SSL is needed.

 * **`noStreamNameSpecified`**: Error definition it is sent when stream id is not specified in the message.

 * **`not_allowed_unregistered_streams`**: This is sent back to the user if the publisher wants to send a stream with an unregistered id and server is configured not to allow this kind of streams.

 * **`no_room_specified`**: This is sent back to the user when there is no room specified in joining the video conference.

 * **`unauthorized_access`**: This is sent back to the user when the token is not validated.

 * **`no_encoder_settings`**: This is sent back to the user when there are no encoder settings available in publishing the stream.

 * **`no_peer_associated_before`**: This is peer to peer connection error definition. It is sent back to the user when there is no peer associated with the stream.

 * **`notSetLocalDescription`**: It is sent when the local description is not sent successfully.

 * **`screen_share_permission_denied`**: It is sent when the user does not allow screen share

We hope this tutorial will give an idea about WebRTC Javascript SDK. If you have a question, please let us know through contact@antmedia.io