This feature running automatically defined script after MP4 Muxing process is finished in Ant Media Server. Let’s have a look at that step by step.

1. [Define run script location in App Settings](1--define-run-script-location-in-app-settings)
2. [Script running instructions](2-script-running-instructions)

### 1- Define run script location in App Settings

Add script setting in `[AMS-DIR]` / `webapps` / `applications(LiveApp or etc.)` / `WEB-INF` / `red5-web.properties`

    settings.muxerFinishScript=/Script-DIR/scriptFile.sh

**The script should be able to executable permission**

Mark the file as executable with below code:

    chmod +x scriptFile.sh

Setting References: [settings.muxerFinishScript Setting](Application-Configuration-Documentation)

### 2- Script running instructions

Server herhangi bir MP4 muxing işlemi bittikten sonra sunucu aşağıdaki code snippetini çalıştırmaktadır.

    /Script-DIR/script.sh fullPathOfMP4File



-Check executable test
-logda filanca scripti çalıştırıyorum diye yazacak
- yapılabilecek işlemler -> custom işlemlerinde mp4 dosyasına bakıyor. Süresi kısaysa dosyası siliyor vb. işlemleri, ftp den bir yerlere atabilir.



Ant Media Server ile MP4 Muxing işlemi bittikten sonra istediğiniz scripti çalıştırabilirsiniz. You can able to run script when Mp4 muxing process is done in Ant Media Server. 

Bu özellikte Muxing işlemi bittikten sonra otomatik olarak scripti çalıştırmaktadır. Bu özellik ile mp4 muxing işlemi bittikten sonra çalıştıracağınız script ile istediğiniz işlemi yapabilirsiniz.


Muxing işi bittikten sonra içeriden birisi çağırıyor. AppSetting in içerisinde 

This is a script file path that is called by Runtime when muxing is finished

settings.muxerFinishScript

note scriptin executeable olması gerekip gerekmediğini araştır. start.sh
izin durumunu araştır. executeable olmadan çalışıyorsa ayrıntıyı girme

logda filanca scripti çalıştırıyorum diye yazacak.

scriptteki ekte(file.getAbsolutePath())) full path veriyor. /usr/local/webapp/

custom işlemlerinde mp4 dosyasına bakıyor. Süresi kısaysa dosyası siliyor vb. işlemleri
ftp den bir yerlere atabilir.


s3 teki olay

gelen http requestin
settings e uzantısı mp4, png olan dosyalar için forward edilecek base url 

başında ve sonunda boşluk olmaması gerekiyor. extension match ediyor mu ona bakıyor. 
base url http://s3.aws.com/selim/

request uri ekleyipte gönderiyor ->  mp4 dosyası istiyorsa /LiveApp/streams/..mp4


hangi url azure, s3 

