You can implement a WebRTC Peer to Peer (1-1) solution with Ant Media Server Javascript SDK. Let’s have a look at that step by step.

1. [Prepare the HTML Page](#1-prepare-the-html-page)
2. [How to join peer to peer connection](#2-how-to-join-peer-to-peer-connection)
3. [How to leave peer to peer connection](#3-how-to-leave-peer-to-peer-connection)
4. [Turn on/turn off camera, mute/unmute mic](#4-turn-on--turn-off-camera--muteunmute-mic)
5. [TURN server may be required for P2P.  Coturn can be used](#5-turn-server-may-be-required-for-p2p--coturn-can-be-used)

Firstly, you need Ant Media Server Enterprise Edition in this solution. Also, you need SSL for your Ant Media Server Instance. If you haven’t got any domain for your Ant Media Server, you can get a free domain in [Freenom](https://www.freenom.com/).

> Quick Link: [Learn How to Install SSL to your Ant Media Server](SSL-Setup) 

### 1. Prepare the HTML Page

In this section you need some CSS & JS in HTML pages.

<img src="https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/antmedia-peer-to-peer.jpg" alt="WebRTC Peer to Peer Communication" align="center" />

Include JavaScript files to your page in the header as follows

```
<head>
...
<script src="https://webrtc.github.io/adapter/adapter-latest.js"></script>
<script src="js/webrtc_adaptor.js"></script>
...
</head>
```

Include Codes to your page in the body as follows.

```
<body>
...
<video id="localVideo" autoplay muted width="480"></video>
<video id="remoteVideo" autoplay controls width="480"></video>
<br /> <br />
<div class="input-group col-sm-offset-2 col-sm-8">
<input type="text" class="form-control" value="stream1" id="streamName" placeholder="Type stream name"> <span class="input-group-btn">
<button onclick="join()" class="btn btn-default" disabled id="join_button">Join</button>
<button onclick="leave()" class="btn btn-default" disabled id="leave_button">Leave</button>
</span>
</div>
<div style="padding:10px">
<button onclick="turnOffLocalCamera()" class="btn btn-default"  >Turn off Camera</button>
<button onclick="turnOnLocalCamera()" class="btn btn-default"  >Turn on Camera</button>

<button onclick="muteLocalMic()" class="btn btn-default"  >Mute Local Mic</button>
<button onclick="unmuteLocalMic()" class="btn btn-default"  >Unmute Local Mic</button>
</div>
...
</body>
```

Include Codes to your page in the script as follows.

```
<script>
...
Define Media Source variable, SDP variable and etc.

Define websocketURL your URL.
var websocketURL = "wss://domain-name.com:5443/WebRTCAppEE/websocket";

var webRTCAdaptor = new WebRTCAdaptor(

## There is something missing here

}
...
</script>
```

### 2. How to join peer to peer connection

When WebRTCAdaptor is initialized successfully, it creates a web socket connection. After a successful connection, the client gets the “initialized” notification from the server. The server basically sends below WebSocket message to the client.

    {
    command: "notification",
    definition: "initialized"
    }

Then clients can send join WebSocket messages to join a peer to peer connection with `join` method. In this example, "join” method performs this operation

    webRTCAdaptor.join(streamId);

join method sends the below WebSocket message to the server.

    {
    command: "join",
    streamId: "{streamId}" 
    }

If join method sends a successful, the server responds below message to the client.

    {
    command: "notification",
    definition: "joined"
    }

### 3. How to leave peer to peer connection

When a new participant leaves the peer to peer connection, the server sends a notification message so that current participants can stop and remove it. This notification also triggers WebRTCAdaptor callback method for the below WebSocket message is;

    {
    command : "leave",
    streamId: "{streamId}"
    }

### 4. Turn on/turn off camera, mute/unmute mic

You can fully control in client-side with WebRTC Adaptor Javascript SDK. 

When you call below function, Client camera will turn off

    webRTCAdaptor.turnOffLocalCamera();

When you call below function, Client camera will turn on

    webRTCAdaptor.turnOnLocalCamera();

When you call below function, Client mic will mute

    webRTCAdaptor.muteLocalMic();

When you call below function, Client mic will unmute

    webRTCAdaptor.unmuteLocalMic();

### 5. TURN server may be required for P2P.  Coturn can be used

You can use TURN Server in WebRTC Peer to Peer Connection. If you want to use TURN Server, you should define `pc_config` in peer.html page.

    var pc_config =
    {
    'iceServers' : 
    [ {
    'urls' : 'turnServerURL',
    'username' : 'turnServerUsername',
    'credential' : 'turnServerCredential'
    } ]
    };

This tutorial will give an idea about WebRTC Peer to Peer Communication applications.

You can analyze and follow the [Peer to Peer Communication Example](https://github.com/ant-media/StreamApp/blob/master/src/main/webapp/peer.html) in the Github also.

You can analyze the example [at the Test Server](https://test.antmedia.io:5443/WebRTCAppEE/peer.html).