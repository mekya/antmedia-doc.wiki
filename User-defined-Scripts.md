This feature running automatically defined script after MP4 Muxing process is finished in Ant Media Server. Let’s have a look at that step by step.

1. [Define run script location in App Settings](1--define-run-script-location-in-app-settings)
2. [Script running instructions](2--script-running-instructions)

### 1- Define run script location in App Settings

Add script setting in `[AMS-DIR]` / `webapps` / `applications(LiveApp or etc.)` / `WEB-INF` / `red5-web.properties`

    settings.muxerFinishScript=/Script-DIR/scriptFile.sh

**The script should be able to executable permission**

Mark the file as executable with below code:

    chmod +x scriptFile.sh

Setting References: [settings.muxerFinishScript Setting](Application-Configuration-Documentation)

### 2- Script running instructions

After the muxing process is finished, the server runs the following code snippets.

    /Script-DIR/scriptFile.sh fullPathOfMP4File

When script finished successfully, AMS writes in INFO log as a below:

    running muxer finish script: ~/test_script_exe.sh /usr/local/antmedia/webapps/LiveApp/streams/test_stream.mp4