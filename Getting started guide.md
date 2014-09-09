jWic samples requires git client and maven 3+, Tomcat/Jetty to build and run.
It can be done easily in the following steps:

1. Checkout jWic sources
    ` git clone https://github.com/xwic/jWic.git`

2. Build sources using maven

    ` cd "de.jwic.samples"`

    ` mvn clean install`

3. For Tomcat deployment put jwic-samples.war from target folder to %CATALINA_HOME%/webapps/ to ROOT folder.

    For Jetty deployment TBD

4. Open browser by `http://localhost:8080/demo/demo.xwic`
