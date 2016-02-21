jWic samples requires git client and maven 3+, Tomcat/Jetty to build and run.
It can be done easily in the following steps:

1. Checkout jWic sources
    ` git clone https://github.com/xwic/jWic.git`

2. Build sources using maven

    ` cd "de.jwic.samples"`

    ` mvn clean install`

3. For Tomcat deployment put jwic-samples.war from target folder to %CATALINA_HOME%/webapps/ to ROOT folder.

   One easy way to run the samples under Eclipse is to install the [Eclipse Jetty Plugin](http://eclipse-jetty.github.io/). Then you can simply run the sample with the Jetty Launcher and the standard settings.

4. Open browser by `http://localhost:8080/demo/demo.xwic`
