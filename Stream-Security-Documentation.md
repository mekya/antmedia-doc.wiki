This guide explains how to control Stream Security on Ant Media Server. Briefly, our stream security procedures are; Accept Undefined Streams, Token Control in Streaming Sources, CORS Filter in Streaming Sources, Hash-Based Token in Streaming Sources, Publisher IP Filter. 

### Accept Undefined Streams

> Accept Undefined Streams feature is available for later versions of the 1.3.4+ version.

This setting shortly; Checking Live Stream is registered in Ant Media Server.

For example: If Stream Publishing enabled Allow All option, everyone can send Live Streaming(RTMP, WebRTC or etc) in Ant Media Server. If Stream Publishing enabled Allow Only In Database option, only registered streaming accept Ant Media Server. Registered mean, Dashboard/App/Live Streams/New Live Streams.

You can find in more detail in here 
http://docs.antmedia.io/en/latest/Configurations.html#settings-file-under-applications settings.acceptOnlyStreamsInDataStore value

### One Time Token Control in Streaming Sources

> Token Control feature is available for later versions of the 1.5.0+ version.

One Time Token Control feature usage is in Dashboard / Application(LiveApp or etc.) / Publish/Play with One-time Tokens section.

![One Time Token](https://antmedia.io/wp-content/uploads/2019/03/One-time-token-in-AMS.png)

By enabling this option, one-time tokens are required for publishing and playing(WebRTC, RTRMP or etc). Publish/Play requests without tokens will not be streamed.

If One-Time Token control option is active, then all publish and play requests should be sent with a token parameter.

**RTMP URL usage:**

    rtmp://[IP_Address]/<Application_Name>/streamID?token=tokenId

**Live Stream / VOD URL usage:**

    http://[IP_Address]/<Application_Name>/streams/streamID.mp4?token=tokenId

**WebRTC usage:**

**-Playing usage:** Again the token parameter should be inserted to play WebSocket message. Also please have a look at the principles described in the [WebRTC playing wiki page](https://github.com/ant-media/Ant-Media-Server/wiki/WebRTC-WebSocket-Messaging-Details#playing-webrtc-stream).

    Secure WebSocket: wss://SERVER_NAME:5443/WebRTCAppEE/websocket
    WebSocket without Secure: ws://SERVER_NAME:5080/WebRTCAppEE/websocket

    {
    command : "play",
    streamId : "stream1",
    token : "tokenId",
    }

**-Publishing usage:** Again the token parameter should be inserted to play WebSocket message. Also please have a look at the principles described in the [WebRTC publishing wiki page](https://github.com/ant-media/Ant-Media-Server/wiki/WebRTC-WebSocket-Messaging-Details#publishing-webrtc-stream).

    Secure WebSocket: wss://SERVER_NAME:5443/WebRTCAppEE/websocket
    WebSocket without Secure: ws://SERVER_NAME:5080/WebRTCAppEE/websocket

    {
    command : "publish",
    streamId : "stream1",
    token : "tokenId",
    }

**Conclusion**

You can use the contact form at antmedia.io or contact @ antmedia dot io e-mail to send your feedback.