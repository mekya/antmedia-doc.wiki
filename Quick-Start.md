For a step-by-step guide, please take a look at the detailed tutorial. Ubuntu kullanıyoruz.

## Step - 1 - Download Ant Media Server

Lisansı satın aldıktan sonra Ant Media websitesinde Downloads(https://antmedia.io/my-account/downloads/) sayfasında  sayfasından Ant Media Server son versiyonu indiriyoruz. 

## Step - 2 - Download Installation Script

Download the install_ant-media-server.sh shell script

    wget https://raw.githubusercontent.com/ant-media/Scripts/master/install_ant-media-server.sh
    chmod 755 install_ant-media-server.sh

You can check the service if it is running

    sudo service antmedia status

## Step - 3 - Install SSL in your Ant Media Server domain

Go to the folder where Ant-Media-Server is installed. Default directory is /usr/local/antmedia
cd /usr/local/antmedia

    sudo ./enable_ssl.sh -d {DOMAIN_NAME}

## Step - 4 - Ultra-Low Latency Publish/Play

https://your-domain-address.com:5443/WebRTCAppEE/index.html

https://your-domain-address.com:5443/WebRTCAppEE/player.html

Örnekler

https://test.antmedia.io:5443/WebRTCAppEE/audio_publish.html

https://test.antmedia.io:5443/WebRTCAppEE/audio_player.html

https://your-domain-address.com:5443/WebRTCAppEE/conference.html

https://your-domain-address.com:5443/WebRTCAppEE/peer.html

https://your-domain-address.com:5443/WebRTCAppEE/play.html?name=testStreaName&playOrder=webrtc

https://your-domain-address.com:5443/WebRTCAppEE/play.html?name=testStreaName&playOrder=hls
