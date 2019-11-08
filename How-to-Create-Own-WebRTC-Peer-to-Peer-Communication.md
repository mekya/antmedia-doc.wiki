This guide describes How to Create Own WebRTC Peer to Peer Communication. You can implement a WebRTC Peer to Peer (1-1) solution with Ant Media Server Javascript SDK. Let’s have a look at that step by step.

At the end of this tutorial, you will learn how to create a basic WebRTC Peer to Peer Communication. This tutorial scope is basics in WebRTC Peer to Peer Communication. For the detailed technical information follow [this link](https://antmedia.io/how-to-create-webrtc-peer-to-peer-communication/).

You need some requirements to build the WebRTC Peer to Peer Communication. Requirements listed below.

```
Requirements:
Ant Media Server Enterprise Edition
SSL for both of Website & Ant Media Server
```

Firstly, you need Ant Media Server Enterprise Edition in this solution. Also, you need SSL in your Website & Ant Media Server. Because of Google Chrome Security rules. If you haven’t got any domain for your Ant Media Server, you can get a free domain in Freenom.

If everything is OK, then we skip to the next step.

### Prepare the HTML Page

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

}
...
</script>
```

You can analyze and follow the [Peer to Peer Example](https://github.com/ant-media/StreamApp/blob/master/src/main/webapp/peer.html) in the Github also.

We hope this tutorial will give an idea about WebRTC Peer to Peer Communication applications. You can analyze the example [at the Test Server](https://test.antmedia.io:5443/WebRTCAppEE/peer.html). If you have a question, please let us know through contact@antmedia.io
