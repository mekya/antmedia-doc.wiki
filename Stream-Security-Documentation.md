This guide explains how to control Stream Security on Ant Media Server. Briefly, our stream security procedures are; Accept Undefined Streams, One Time Token Control in Streaming Sources, CORS Filter in Streaming Sources, Hash-Based Token in Streaming Sources, Publisher IP Filter. 

## 1- Accept Undefined Streams

> Accept Undefined Streams feature is available for later versions of the 1.3.4+ version.

This setting shortly; Checking Live Stream is registered in Ant Media Server.

For example: If Stream Publishing enabled Allow All option, everyone can send Live Streaming(RTMP, WebRTC or etc) in Ant Media Server. If Stream Publishing enabled Allow Only In Database option, only registered streaming accept Ant Media Server. Registered mean, Dashboard/App/Live Streams/New Live Streams.

You can find in more detail in here 
http://docs.antmedia.io/en/latest/Configurations.html#settings-file-under-applications settings.acceptOnlyStreamsInDataStore value

## 2- One Time Token Control in Streaming Sources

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

## 3- CORS Filter in Streaming Sources

CORS(Cross-Origin Resource Sharing) Filter is active by default.

If you remove CORS Filters in Applications(LiveApp or etc.), you should remove CORS Filters section in ServerFolder / webapps / Application(LiveApp or etc.) / WEB-INF / web.xml

![CORS Filter in Application](https://antmedia.io/wp-content/uploads/2019/03/CORS-Filter-in-Application.png)

If you remove CORS Filters in root, you should remove CORS Filters section in ServerFolder / webapps / root / WEB-INF / web.xml

![CORS Filter in Root](https://antmedia.io/wp-content/uploads/2019/03/CORS-Filter-in-root.png)

> If you remove CORS Filter, everyone can use your resources (m3u8, mp4 or etc) files and URL’s

## 4- Hash-Based Token in Streaming Sources

> Hash-Based Token feature is available for later versions of the 1.6.2+ version.

Firstly, the settings should be enabled from the settings file of the application.

    settings.hashControlPublishEnabled=false
    settings.hashControlPlayEnabled=false
    tokenHashSecret=

Set true “settings.hashControlPublishEnabled” to enable secret based hash control for publishing operations, and “settings.hashControlPlayEnabled=” for playing operations.

> Also, do not forget to define a secret key for generating a hash value.

### Publishing Scenario

**Step 1. Generate a Hash**

You need to generate a hash value using the formula sha256(STREAM_ID + ROLE + SECRET) for your application and send to your clients. The values used for hash generation are:

    STREAM_ID: The id of stream, generated in Ant Media Server.
    ROLE: It is either "play or "publish"
    SECRET: Shared secret key (should be defined in the setting file)

**Step 2. Request with Hash**

The system controls hash validity during publishing or playing.

**RTMP Publishing:** You need to add a hash parameter to RTMP URL before publishing. Sample URL:

    rtmp://[IP_Address]/<Application_Name>/<Stream_Id>?token=hash

**WebRTC Publishing:** Hash parameter should be inserted to publish WebSocket messages.

    {
    command : "publish",
    streamId : "stream1",
    token : "hash",
    }

### Playing Scenario 

**Step 1. Generate a Hash**

You need to generate a hash value using the formula sha256(STREAM_ID + ROLE + SECRET) for your application and send to your clients. The values used for hash generation are:

    STREAM_ID: The id of stream, generated in Ant Media Server.
    ROLE: It is either "play or "publish"
    SECRET: Shared secret key (should be defined in the setting file)

**Step 2. Request with Hash**

**Live Stream/VoD Playing:** Same as publishing, the hash parameter is added to the URL. Sample URL:

    http://[IP_Address]/<Application_Name>/streams/<Stream_Id_or_Source_Name>?token=hash

**WebRTC Playing:** Again the hash parameter should be inserted to play WebSocket message.

    {
    command : "play",
    streamId : "stream1",
    token : "hash",
    }

> Please have a look at the principles described in the [WebRTC WebSocket wiki page](https://github.com/ant-media/Ant-Media-Server/wiki/WebRTC-WebSocket-Messaging-Details).

### Evaluation of the Hash

If related settings are enabled, Ant Media Server first generates hash values based on the formula sha256(STREAM_ID + ROLE + SECRET) using streamId, role parameters and secret string which is defined in the settings file.

Then compare this generated hash value with the client's hash value during authentication.

Once the hash is successfully validated by Ant Media Server, the client is granted either to publish or play according to application setting and user request.

## 5- Publisher IP Filter

> Publisher IP Filter feature is available for later versions of the 1.9.0+ version.

Publisher IP filter feature allows you to specify the IP addresses allowed for publishing. You can define multiple allowed IPs in CIDR format as comma (,) separated.

To enable publisher IP filtering you must set `settings.allowedPublisherIps` in `AMS_DIR/webapps/<App_Name>/WEB_INF/red5.properties` file with the allowed IP addresses.

    Example: settings.allowedPublisherIps=10.20.30.40/24,127.0.0.1/32 allows IPs 10.20.30.[0-255] and 127.0.0.1.

You can [read more](https://whatismyipaddress.com/cidr/) about CIDR notation.

## Conclusion

You can use the contact form at antmedia.io or contact @ antmedia dot io e-mail to send your feedback.