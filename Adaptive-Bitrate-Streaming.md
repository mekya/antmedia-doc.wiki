- What is Adaptive Bitrate Streaming?
Terminology: Multibitrate, Adaptive bitrate, dynamic streaming

- Why to Use Adaptive bitrate?
- How to use Adaptive bitrate?
   - Web panel `App > Settings > Adaptive Bitrate`
   - Configuration file `{INSTALL_DIR}/webapps/{APP_NAME}/WEB-INF/red5-web.properties`
        `settings.encoderSettingsString=360,800000,64000,240,500000,32000``
         Resolution height,Video bitrate per second, Audio bitrate per second

- HLS Adaptive Streaming, WebRTC Adaptive Streaming