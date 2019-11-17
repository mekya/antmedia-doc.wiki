Ant Media Server can pull IP Camera streams easily and it can be configured on the management panel. In other words, you don’t need to write any commands or use the terminal to add IP Cameras.

The main critical point is that the IP Cameras should support the ONVIF standard. In fact, the majority of manufacturers already support this standard because ONVIF makes it easy to manage IP Cameras. All CRUD(Create-Read-Update-Delete) and PTZ(Pan-Tilt-Zoom) operations are based on well-defined SOAP messages.

![Onvif](https://raw.githubusercontent.com/mekya/antmedia-doc/master/onvif.jpeg)

Let’s have a look at how to pull stream from IP Camera.

# Add IP Camera

Select `LiveApp` from applications on the left side menu, then click `New Live Stream` and select “IP Camera”. Fill camera name, camera username, and camera password. You should define the ONVIF URL of IP Camera. Generally, it is http://IP-ADDRESS-OF-IPCAMERA:8080.  Another promising feature comes :) You can use “auto-discovery” feature! If cameras and servers are in the same subnet, Ant Media Server automatically discovers them. The screenshot of the auto-discovery result is shown below.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/addipcamera.png)

# TODO: Add auto-discovery screenshot

If the IP cameras are reachable and configured correctly, Ant Media Server adds their streams as live streams and starts to pull streams from them. You can see its status on the management panel.

To watch the stream, just click the Play button on Actions.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/watchipcameras.png)

Also, you can switch to Grid view if you have more than one camera and want to see them simultaneously.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/grid.png)

# Record IP Camera Streams

The Ant Media Server can save IP Camera streams as MP4 format. In addition, it record streams with defined periods such one hour, ten hours interval. You can see these recorded files on the VoD tab in the management panel.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/streams.png)

We hope you will be happy about this feature and the good news is that it is offered in Community Edition. In other words, it is free! Please keep in touch because we are releasing new versions, of course, new features. If you have any questions or comments,  just send an email to contact at antmedia dot io or fill the <a href="https://antmedia.io/#contact">contact form..</a>