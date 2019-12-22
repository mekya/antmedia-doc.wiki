You can use Play.html page on your website with Iframe. Play.html page is in the Application folder on Ant Media Server. 

### You can use 4 parameters in play.html

1. "id": the stream id to play. It is mandatory.
2. "token": the token to play the stream. It's mandatory if token security is enabled on the server side.
3. "autoplay": To start playing automatically if streams are available. Optional. The default value is true
4. "playOrder": the order which technologies is used in playing. Optional. Default value is "webrtc,hls". possible values are "hls,webrtc","webrtc","hls"

**You can use play.html in Iframe as below:**

`<iframe width="560" height="315" src="https://your_domain_name:5443/LiveApp/play.html?name=125214322064017559554903" frameborder="0" allowfullscreen></iframe>`





    