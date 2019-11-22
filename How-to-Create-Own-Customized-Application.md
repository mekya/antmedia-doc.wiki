Ant Media continues to provide convenience to users with new features. There are two options to create a new application. Additionally, 2 ways are also easy to create a new app.

Let's have a look at the ways to create a new app.

## Available in Ant Media Server below version of 1.8.1

### Recreate from Existing Apps

**Step 1:** 

Copy Application(LiveApp or etc.) folder located under /webapps folder and paste with your application name.

**Step 2:** 

Customize the app according to your needs. Configure your app according to below Configuration.

**Change the app names in the webapps/<AppName>/WEB-INF/web.xml (if you build, find it in /src/main/webapp)**

* `<display-name><AppName></display-name>`
* `<context-param>
	<param-name>webAppRootKey</param-name>
	<param-value>/<AppName></param-value>
   </context-param>`

**Change the app names in the webapps/<AppName>/WEB-INF/red5-web.properties (if you build, find it in /src/main/webapp)**

* `webapp.contextPath=/<AppName>`
* `db.app.name=<AppName>`
* `db.name=<AppName>`

**Edit related HTML files: index.html, play.html (for WebRTCApps)**

* Change websocket URL with your app name. Example: 	
`var path =  location.hostname + ":" + location.port + "/<AppName>/websocket";`

**Step 4:** 

Restart Ant Media Service

`sudo service antmedia restart`


## Available in Ant Media Server above version of 1.8.1

### Create app with create_app.sh

Create a new application so simple with create_app.sh script.

**Step 1:**

create_app.sh usage in below.

`sudo ./create_app.sh applicationName AMS-Folder-Path`

For example:

`sudo ./create_app.sh streamHive /usr/local/antmedia`

**Step 2:**

Restart Ant Media Service

`sudo service antmedia restart`

## Conclusion

If everything is OK, you will see your new application in Dashboard like the below image.

![Ant Media Server New Application](https://i1.wp.com/antmedia.io/wp-content/uploads/2019/11/ant-media-server-new-application.png)

You can use the contact form at antmedia.io or contact at antmedia dot io e-mail to send your feedback.