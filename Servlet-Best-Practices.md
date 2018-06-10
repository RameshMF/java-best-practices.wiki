### Perform Costly One-Time Operation in Servlet init() Method
Use a servlet's init() method to perform any costly one-time initialization operations. Examples include:

Setting up resource pools.
Retrieving common data from a database that can be cached in the mid-tier to reduce warm-up time.
The destroy() method can be used to execute operations that release resources acquired in the init() method.

Improve Performance by Loading Servlet Classes at OC4J Startup
By default, OC4J loads a servlet when the first request for it is made. OC4J also allows you to load servlet classes when the JVM that runs the servlet is started. To do this, add the <load-on-startup> sub-element to the <servlet> element in the application's web.xml configuration file.

For example, add the <load-on-startup> as follows:
```java
<servlet>
<servlet-name>viewsrc</servlet-name>
<servlet-class>ViewSrc</servlet-class>
<load-on-startup>
</servlet>
```
Using the load-on-startup facility increases the start-up time for your OC4J process but decreases first-request latency for servlets.

Using Oracle Enterprise Manager, you can also specify that OC4J load an entire Web module on startup. To specify that a Web module is to be loaded on startup, select the Web site Properties page for an OC4J instance, and then select the Load on Startup checkbox.

### Watch for Unused Sessions When Debugging
You should regularly monitor your applications to look for unused sessions. It is easy to inadvertently write servlets that do not invalidate their sessions. Without access to application source code, you may not be aware that it could be causing problems for your production host(s), but sooner or later you may notice higher memory consumption than expected. You can check for unused sessions or sessions which are not being properly invalidated using the session metrics: sessionActivation.time, sessionActivation.completed, and sessionActivation.active.

Watch for Abnormal Session Usage When Debugging
The following is an example that shows an application that creates sessions but never uses them.

The following are metrics for a JSP under /oc4j/<application>/WEBs/<context>:
```java
session.Activation.active: 500 ops
session.Activation.completed: 0 ops
```
This application created 500 sessions that are all still active. Possibly, this indicates that the application makes unnecessary use of the sessions. Over time, it will cause memory or CPU consumption problems.

A well-tuned application shows sessionActivation.active with a value that is less than sessionActivation.completed before the session time out. This indicates that the sessions are probably being used and cleaned up.

Suppose you have a servlet that uses sessions effectively and invalidates them appropriately. Then, you might see a set of metrics such as the following:
```java
session.Activation.active: 2 ops
session.Activation.completed: 500 ops
```
The fact that two sessions are active when more than 500 have been created and completed indicates that sessions are being invalidated after use.

### Load Servlet Session Security Routines at Startup
OC4J uses the class java.security.SecureRandom for secure seed generation. The very first call to this method is time consuming. Depending on how your system is configured for security, this method may not be called until the very first request for a session-based servlet is received. One alternative is to configure the application to load on startup in the application's web.xml configuration file and to create an instance of SecureRandom during the class initialization of the application. The result will be a longer OC4J startup time in lieu of a delay in servicing the first request.

Do One-time Resource Allocation and Cleanup in `init()` and `destroy()` Methods.
`init(`) and `destroy()` methods are only called during the servlet initialization and destruction respectively.

### Use HTTP Servlet.doPost() for Requests That Update Database
The HTTP specification states that the GET method should be idempotent and free of side effects. Proxies and caches along the route from client to mid-tier, as well as a user pressing the reload button, could cause the GET method at the mid-tier to be called more than once.

HTTP POST is not assumed to be idempotent. Browsers typically require client confirmation before another POST operation, and intermediate proxies/caches do not retry or cache the result of a POST. However, a failure may require the client to manually retry (press RELOAD or press BACK on the browser and then re-submit), which is not safe unless the update is idempotent.

Hence, it is important to use POST instead of GET for these kinds of updates. Some practices to be aware of are:

Applications can warn users about potential duplicate requests. This can be implemented by encoding a unique request-id in a hidden form field and writing the request-id of each update request to the database. An update request first compares its request-id with those of already-processed requests in the database and warns the user about a potential duplicate if there is a match. Because the user may have intended to submit two separate and unique updates, the system cannot make duplicate suppression transparent.
Another good practice is to label non-idempotent submit buttons with advice against reloading or re-submitting the current page and provide instructions on which application level logs should be consulted should a failure occur. Because this is easier to do than implementing request-ids, this is a more common practice.

### Avoid Duplicating Libraries
Avoid duplicating copies of the same library at different location in your application server. Duplication of class libraries can lead to several classloading problems and may consume additional memory and disk space. If your class library is used by multiple applications, then you can put it at the application server level by using the <library> tag in `application.xml`. Or, use the <parent> attribute in server.xml to share libraries in two applications.

If you have a library that is shared between multiple modules in the same application, i.e. two web modules in the same EAR file, then use the WAR file manifest's CLASSPATH to share the class libraries between the modules instead of duplicating the libraries in the WEB-INF/lib for every module. In order to enable the CLASSPATH in a WAR file manifest, the following has to be defined in orion-web.xml:
```java
<web-app-class-loader include-war-manifest-class-path="true" />
```
Use Resource Loading Appropriately
If you are using dynamic classloading or are loading a resource, for example, properties file in your application, use the correct loader.

If you call Class.forName(), always explicitly pass the loader returned by Thread.currentThread().getContextClassLoader.

If you are loading a properties file, use `Thread.currentThread().getContextClassLoader().getResourceAsStream()`.

