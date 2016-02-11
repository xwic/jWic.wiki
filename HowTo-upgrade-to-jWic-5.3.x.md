## Introduction

In jWic 5.3.x version we did mainly enhance the library by
* adding charts control functionality based on JS open source libary chartjs (http://www.chartjs.org/)
* including controls for mobile devices based on jquery mobile project (http://jquerymobile.com/)

**Please enjoy new functionality brought to you with this release!**

Beside that we also decided to move jwic web resources like images, js-files, etc. into a dedicated resources project. This way it's no longer needed to copy those files into your own server projects and you can simply access those by using the class resource loader. Also in case you want to update to a future version there's no need anymore to take care yourself updating those files. This brings in some small adjustments you have to do which I would like to explain step-by-step

## Upgrade guide (step-by-step)

1. On your existing project, first thing you have to do is to set new jWic version 


`<dependency>
<groupId>de.xwic.jwic</groupId>
<artifactId>jwic-core</artifactId>
<version>${mvnDependencyVersionxWicjWic}</version>
</dependency>
`
			<dependency>
				<groupId>de.xwic.jwic</groupId>
				<artifactId>jwic-controls</artifactId>
				<version>${mvnDependencyVersionxWicjWic}</version>
			</dependency>