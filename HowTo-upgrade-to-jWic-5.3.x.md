## Introduction

In jWic 5.3.x version we did mainly enhance the library by
* adding charts control functionality based on JS open source libary chartjs (http://www.chartjs.org/)
* including controls for mobile devices based on jquery mobile project (http://jquerymobile.com/)

**Please enjoy new functionality brought to you with this release!**

Beside that we also decided to move jwic web resources like images, js-files, etc. into a dedicated resources project. This way it's no longer needed to copy those files into your own server projects and you can simply access those by using the class resource loader. Also in case you want to update to a future version there's no need anymore to take care yourself updating those files. This brings in some small adjustments you have to do which I would like to explain step-by-step

## Upgrade guide (step-by-step)

* On your existing project, first thing you have to do is to set new jWic version in 

main pom.xml:

    <mvnDependencyVersionxWicjWic>5.3.0</mvnDependencyVersionxWicjWic>

    <dependency>
      <groupId>de.xwic.jwic</groupId>
      <artifactId>jwic-core</artifactId>
      <version>${mvnDependencyVersionxWicjWic}</version>
    </dependency>

    <dependency>
      <groupId>de.xwic.jwic</groupId>
      <artifactId>jwic-controls</artifactId>
      <version>${mvnDependencyVersionxWicjWic}</version>
    </dependency>

* Please also add the jwic-web project reference. 

Here we did add the resources:

    <dependency>
      <groupId>de.xwic.jwic</groupId>
      <artifactId>jwic-web</artifactId>
      <version>${mvnDependencyVersionxWicjWic}</version>
    </dependency>

* Open pom.xml of your server project and also add the jwic-web dependency here so that the jar gets included

* Open web.xml of your server project. Here we need to register classpath resource loader similar to cp loader for static js-files. 

Please add here the following:

    <servlet>
      <servlet-name>cpres</servlet-name>
      <servlet-class>de.jwic.web.ClasspathResourceServlet</servlet-class>
      <init-param>
	      <param-name>classresource</param-name>
	      <param-value>false</param-value>
      </init-param>
    </servlet>
  
    <servlet>
      <servlet-name>jwicres</servlet-name>
      <servlet-class>de.jwic.web.ClasspathResourceServlet</servlet-class>
      <init-param>
	      <param-name>classresource</param-name>
	      <param-value>true</param-value>
      </init-param>
    </servlet>

    <servlet-mapping>
      <servlet-name>cpres</servlet-name>
      <url-pattern>/cp/*</url-pattern>
    </servlet-mapping>

    <servlet-mapping>
      <servlet-name>jwicres</servlet-name>
      <url-pattern>/jwic/*</url-pattern>
    </servlet-mapping>

* As a last configuration step we also have to make sure that velocity.WebEngine.properties gets updated. You should find the file in WEB-INF/jwic folder within your server project. 

Please set following configuration:

    runtime.log=${rootPath}/WEB-INF/velocity.WebEngine.log
    resource.loader=file, class
    file.resource.loader.description=Velocity File Resource Loader
    file.resource.loader.class=org.apache.velocity.runtime.resource.loader.FileResourceLoader
    file.resource.loader.path=${rootPath}
    file.resource.loader.cache=true
    file.resource.loader.modificationCheckInterval=2
    class.resource.loader.description=Velocity Classpath Resource Loader
    class.resource.loader.class=org.apache.velocity.runtime.resource.loader.ClasspathResourceLoader

From configuration perspective that's it already. Now you can remove the jwic resources you have had before in web_root/jwic. This is no longer needed, as now the jwic resources will directly by loaded from the jwic-web jar.

Have fun!

The jWic team