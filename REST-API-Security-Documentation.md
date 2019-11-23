This guide explains how to Control REST API Security on Ant Media Server. We have prepared a REST IP Filter for REST API security.

### IP Filter in REST API

IP Filter feature usage is in Dashboard / Application(LiveApp or etc.) / Use IP Filtering for RESTful API section.

> Important Note: IP Filter feature is available for later versions of the 1.6.2+ version.

![REST API Filter](https://antmedia.io/wp-content/uploads/2019/03/RESTFUL-API-in-settings.png)

If you want some IP addresses to be able to access REST APIs, you should add IP’s or IP Ranges in Dashboard / Application / Settings / Use IP Filtering for RESTful API.

> If you delete 127.0.0.1, localhost web panel will no longer work. We have added 127.0.0.1 feature to people who have the same network. You can delete 127.0.0.1 if you do not want people with the same network to access REST APIs.

If you remove REST Filter in AMS, you should delete below codes in SERVER_FOLDER/webapp/Application(LiveApp or etc.)/WEB-INF/web.xml

    <filter>
    <filter-name>AuthenticationFilter</filter-name>
    <filter-class>io.antmedia.console.rest.AuthenticationFilter</filter-class>
    </filter>

    <filter-mapping>
    <filter-name>AuthenticationFilter</filter-name>`
    <url-pattern>/rest/*</url-pattern>
    </filter-mapping>

> If you delete AuthenticationFilter code block in Application, Everyone access your REST API.

**Conclusion**

You can use the contact form at antmedia.io or contact @ antmedia dot io e-mail to send your feedback.