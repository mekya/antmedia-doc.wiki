Ant Media continues to provide convenience to users with new features. Create a new application so basic with create_app.sh script. There are two options for create a new application. 

Let's have a look at the options for creating a new app.

## Below in Ant Media Server 1.8.1 version

### Recreate from Existing Apps

**Step 1:** 

Copy Application(LiveApp or etc.) folder located under /webapps folder and paste with your application name.

**Step 2:** 

Customize the app according to your needs.

**Step 3:** 

Configure your app according to described in the Configuration section of this document.

**Step 4:** 

Restart Ant Media Service

`sudo service antmedia restart`


## Above in Ant Media Server 1.8.1 version

### Create app with create_app.sh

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