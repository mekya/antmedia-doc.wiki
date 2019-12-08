<!-- > Add below subtitles 
> 1. How to join room
> 2. How to publish room
> 3. How to play streams in the room
>   * Server notifications about new stream joined/leaved
-->

You can implement a WebRTC conference (N-N) solution with Ant Media Server Javascript SDK. 

1. [Prepare the HTML Page](#1--prepare-the-html-page)
2. [How to join room](#2-how-to-join-room)
3. [How to publish streams in the room](#3-how-to-publish-stream-in-the-room)
4. [How to play streams in the room](#4-how-to-play-stream-in-the-room)
5. [Server notifications about new stream joined/leaved](#5-server-notifications-about-new-stream-joinedleaved)

You can implement a WebRTC conference (N-N) solution with Ant Media Server Javascript SDK in Enterprise Edition. Let’s have a look at that step by step. Before starts make sure that you've installed SSL to your Ant Media Server Enterprise Edition. If you haven’t got any domain for your Ant Media Server, you can get a free domain in [Freenom](https://www.freenom.com/).

> Quick Link: [Learn How to Install SSL to your Ant Media Server](SSL-Setup) 

### 1- Prepare the HTML Page

In this section you need some CSS & JS in HTML pages.

<img src="https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/antmedia-conference-room.jpg" alt="Conference Room Example" align="center" />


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
<div class="jumbotron">
<div id="players">
<div class="col-sm-3">
<video id="localVideo" autoplay muted></video>
</div>
</div>

<div class="row">
<div class="col-sm-6 col-sm-offset-3">
<p>
<input type="text" class="form-control" value="room1" id="roomName" placeholder="Type room name">
</p>
<p>
<button onclick="joinRoom()" class="btn btn-info" disabled id="join_publish_button">Join Room</button>
<button onclick="leaveRoom()" class="btn btn-info" disabled id="stop_publish_button">Leave Room</button>
</p>

<span class="label label-success" id="broadcastingInfo"
style="font-size: 14px; display: none" style="display: none">Publishing</span>
</div>
</div>
...
</body>
```

Include Codes to your page in the script as follows.

```
<script>
...
Define Media source variable, SDP variable and etc.

Define websocketURL your URL.
var websocketURL = "wss://domain-name.com:5443/WebRTCAppEE/websocket";

var webRTCAdaptor = new WebRTCAdaptor(

}
...
</script>
```
### 2. How to join room

When WebRTCAdaptor is initialized successfully, it creates a web socket connection. After a successful connection, the client gets the “initialized” notification from the server. The server basically sends below WebSocket message to the client.

    {
    command: "notification",
    definition: "initialized"
    }

Then clients can send join WebSocket messages to join a conference room with `joinRoom` method. In this example, "joinRoom” method performs this operation

    webRTCAdaptor.joinRoom(roomId , streamId);

joinRoom method sends the below WebSocket message to the server.

    {
    command: "joinRoom",
    room: "{roomId}" 
    }

### 3. How to publish stream in the room

For publishing; just call publish method as follows. ‘token’ parameter is required if a one-time token is enabled.

    webRTCAdaptor.publish(streamId, token);

publish method basically sends the below WebSocket message.

    {
    command: "publish",
    streamId: "the_stream_id_of_client",
    token: "the_id_of_token"
    }


### 4. How to play stream in the room

For playing; call the play method such as; ‘token’ parameter is required if one-time token is enabled.

    webRTCAdaptor.play(streamId, token);

Play method sends the below WebSocket message to the server.

    {
    command: "play",
    streamId: "id_of_stream_for_playing",
    token: "the_id_of_token",
    room: "the_id_of_room"
    }

### 5. Server notifications about new stream joined/leaved

When a new participant joins the room after the client, the server sends a notification message so that current participants can play it. WebRTCAdaptor callback method is invoked for the below WebSocket message;

    {
    command : "notification",
    definition : "streamJoined",
    streamId: "new_stream_id_joined_the_room"
    }

When a new participant leaves the room, the server sends a notification message so that current participants can stop and remove it. This notification also triggers WebRTCAdaptor callback method for the below WebSocket message is;

    {
    command : "notification",
    definition : "streamLeaved",
    streamId: "stream_id_leaved_the_room"
    }

You can analyze and follow the [Conference Example](https://github.com/ant-media/StreamApp/blob/master/src/main/webapp/conference.html) in the Github also.

We hope this tutorial will give an idea about WebRTC conference applications. You can analyze the example [at the Test Server](https://test.antmedia.io:5443/WebRTCAppEE/conference.html). If you have a question, please let us know through contact@antmedia.io
