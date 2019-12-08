<!--  * Do not add test server link because it's not a large server and it's already being used in demo and other 
 users. In addition, most of the users use the default streams and it causes errors. Instead give the link to 
 start an instance in AWS or Azure and let them know the related sample in the project.
 * Do not tell installation both publishing and playing
-->

Ant Media Server provides a WebSocket interface in publishing and playing WebRTC streams. In this document, 
you will learn the basics of WebRTC JavaScript SDK. Also, you will learn JavaScript Error Callbacks.

| Function & Parameters                                                                     	| Description                                                                                                                                                                                                	|
|-------------------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| this.getUserMedia = <br>function (mediaConstraints, audioConstraint) {}                   	| To get access to audio and video input from the client.                                                                                                                                                    	|
| this.openScreen = <br>function(audioConstraint, openCamera)                               	| For the share screen, call this function.                                                                                                                                                                  	|
| this.openStream = <br>function(mediaConstraints) {}                                       	| Open media stream, it may be screen, camera or audio.                                                                                                                                                      	|
| this.closeStream = <br>function () {}                                                     	| Closes stream, if you want to stop peer connection, call stop(streamId).                                                                                                                                   	|
| this.checkExtension = <br>function() {}                                                   	| Checks chrome screen share extension is avaiable.	<br>* if exists it call callback with "screen_share_extension_available"                                                                                  	|
| this.enableMicInMixedAudio = <br>function(enable) {}                                      	| Enable Microphone in Mixed Audio.                                                                                                                                                                          	|
| this.publish = <br>function (streamId, token) {}                                          	| When publish to stream, call this function.                                                                                                                                                                	|
| this.joinRoom = <br>function (roomName, streamId) {}                                      	| You can use N to N WebRTC, call Join Room function.<br>Check this: [Conference Call](#WebRTC-Conference-Call)                                                                                              	|
| this.play = <br>function (streamId, token, roomId) {}                                     	| When play the stream in N to N WebRTC, call this function.                                                                                                                                                 	|
| this.stop = <br>function(streamId) {}                                                     	| When stop the stream, call this function.                                                                                                                                                                  	|
| this.join = <br>function(streamId) {}                                                     	| When join the stream in WebRTC, call this function.                                                                                                                                                        	|
| this.leaveFromRoom = <br>function(roomName) {}                                            	| Leave from room, call this function.                                                                                                                                                                       	|
| this.leave = <br>function (streamId) {}                                                   	| Leave the stream, call this function.                                                                                                                                                                      	|
| this.getStreamInfo = <br>function(streamId) {}                                            	| Returns information about a stream                                                                                                                                                                         	|
| this.gotStream = <br>function (stream) {}                                                 	| Got stream                                                                                                                                                                                                 	|
| this.switchVideoCapture = <br>function(streamId) {}                                       	| Switch video capture                                                                                                                                                                                       	|
| this.switchDesktopCapture = <br>function(streamId) {}                                     	| Switch desktop capture                                                                                                                                                                                     	|
| this.switchVideoSource = <br>function (streamId, mediaConstraints, onEndedCallback) {}    	| Switch video source                                                                                                                                                                                        	|
| this.onTrack = <br>function(event, streamId) {}                                           	| On track                                                                                                                                                                                                   	|
| this.iceCandidateReceived = <br>function(event, streamId) {}                              	| When ice candidate messages received                                                                                                                                                                       	|
| this.initPeerConnection = <br>function(streamId) {}                                       	| Init peer connection                                                                                                                                                                                       	|
| this.closePeerConnection = <br>function(streamId) {}                                      	| When Close peer connection                                                                                                                                                                                 	|
| this.signallingState = <br>function(streamId) {}                                          	| Signalling state                                                                                                                                                                                           	|
| this.iceConnectionState = <br>function(streamId) {}                                       	| Ice connection state                                                                                                                                                                                       	|
| this.gotDescription = <br>function(configuration, streamId) {}                            	| Got description                                                                                                                                                                                            	|
| this.turnOffLocalCamera = <br>function() {}                                               	| Turn off local camera                                                                                                                                                                                      	|
| this.turnOnLocalCamera = <br>function() {}                                                	| Turn on local camera                                                                                                                                                                                       	|
| this.muteLocalMic = <br>function() {}                                                     	| Mute local mic                                                                                                                                                                                             	|
| this.unmuteLocalMic = <br>function() {}                                                   	| if there is audio it calls callbackError<br>with "AudioAlreadyActive" parameter                                                                                                                            	|
| this.takeConfiguration = <br>function (idOfStream, configuration, typeOfConfiguration) {} 	| Take configuration                                                                                                                                                                                         	|
| this.takeCandidate = <br>function(idOfTheStream, tmpLabel, tmpCandidate) {}               	| Take candidate                                                                                                                                                                                             	|
| this.addIceCandidate = <br>function(streamId, candidate) {}                               	| Add ice candidate                                                                                                                                                                                          	|
| this.startPublishing = <br>function(idOfStream) {}                                        	| Start Publishing                                                                                                                                                                                           	|
| this.getVideoSender = <br>function(streamId) {}                                           	| If we have multiple video tracks in coming versions, <br>this method may cause some issues                                                                                                                 	|
| this.changeBandwidth = <br>function(bandwidth, streamId) {}                               	| Bandwidth is in kbps                                                                                                                                                                                       	|
| this.getStats = <br>function(streamId) {}                                                 	| Get stats                                                                                                                                                                                                  	|
| this.enableStats = <br>function(streamId) {}                                              	| Enable stats                                                                                                                                                                                               	|
| this.closeWebSocket = <br>function() {}                                                   	| * After calling this function, create new WebRTCAdaptor instance, <br>don't use the the same objectone<br>* Because all streams are closed on server side as well <br>when websocket connection is closed. 	|

This documentation is for developers who need to callbacks and their descriptions for WebRTC operations.


### WebRTC JavaScript Error Callbacks 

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
