<!--  * Do not add test server link because it's not a large server and it's already being used in demo and other 
 users. In addition, most of the users use the default streams and it causes errors. Instead, give the link to 
 start an instance in AWS or Azure and let them know the related sample in the project.
 * Do not tell installation both publishing and playing
-->

Ant Media Server provides a WebSocket interface in publishing and playing WebRTC streams. In this document, 
you will learn the basics of WebRTC JavaScript SDK and JavaScript Error Callbacks.

**`WebRTCAdaptor`** Object has following methods:

* **`getUserMedia(mediaConstraints, audioConstraint)`**: It's called to get access to audio and video sources in the browser
* **`openScreen(audioConstraint, openCamera)`**: It's called to access the screen sharing session
* **`openStream(mediaConstraints)`**: It's called to open screen, camera or audio resources
* **`closeStream(streamId)`**: Closes stream, if you want to stop peer connection, call stop(streamId)
* **`checkExtension()`**: Checks chrome screen share extension is avaiable. If exists it call callback with "screen_share_extension_available".
* **`enableMicInMixedAudio(enable)`**: Enable Microphone in Mixed Audio.
* **`publish(streamId, token)`**: It's called to publish stream
* **`joinRoom(roomName, streamId)`**: You can use N to N WebRTC, call Join Room function. Check this: [Conference Call](#WebRTC-Conference-Call)
* **`play(streamId, token, roomId)`**: When play the stream in N to N WebRTC, call this function.
* **`stop(streamId)`**: When stop the stream, call this function.
* **`join(streamId)`**: When join the stream in WebRTC, call this function.
* **`leaveFromRoom(roomName)`**: Leave from room, call this function.
* **`leave(streamId)`**: Leave the stream, call this function.
* **`getStreamInfo(streamId)`**: Returns information about a stream.
* **`gotStream(stream)`**: This function, reassign stream values.
* **`switchVideoCapture(streamId)`**: This function provide to switch video capture.
* **`switchDesktopCapture(streamId)`**: Switch desktop capture.
* **`switchVideoSource(streamId, mediaConstraints, onEndedCallback)`**: Switch video source.
* **`onTrack(event, streamId)`**: This function track to peer connections.
* **`iceCandidateReceived(event, streamId)`**: This function called when ice candidate messages received.
* **`initPeerConnection(streamId)`**: This function called starting Init peer connection.
* **`closePeerConnection(streamId)`**: When Close peer connection.
* **`signallingState(streamId)`**: Return signalling state.
* **`iceConnectionState(streamId)`**: Return Ice connection state.
* **`gotDescription(configuration, streamId)`**: Check peer connection descriptions.
* **`turnOffLocalCamera()`**: Turn off local camera.
* **`turnOnLocalCamera()`**: Turn on local camera.
* **`muteLocalMic()`**: Mute local mic.
* **`unmuteLocalMic()`**: if there is audio it calls callbackError with "AudioAlreadyActive" parameter.
* **`takeConfiguration(idOfStream, configuration, typeOfConfiguration)`**: Take configuration.
* **`takeCandidate(idOfTheStream, tmpLabel, tmpCandidate)`**: Take candidate.
* **`addIceCandidate(streamId, candidate)`**: Add ice candidate.
* **`startPublishing(idOfStream)`**: Start Publishing.
* **`getVideoSender(streamId)`**: If we have multiple video tracks in coming versions, this method may cause some issues.
* **`changeBandwidth(bandwidth, streamId)`**: Bandwidth is in kbps.
* **`getStats(streamId)`**: return WebRTC stats.
* **`enableStats(streamId)`**: Enable stats, setting interval 5 sec.
* **`closeWebSocket(streamId)`**: After calling this function, create new WebRTCAdaptor instance, don't use the the same objectone. * Because all streams are closed on server side as well when websocket connection is closed.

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