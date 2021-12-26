# Developer Getting Started Guide

This page is for tips and tricks for developers who want to build WebGoat themselves and think about contributing to WebGoat.

## Basic understanding

Development and test of WebGoat can be done on Microsoft Windows, Apple MacOS or a Linux based OS.
WebGoat is finally packaged and released as Java jar files and docker containers on Docker Hub. The end result should be runnable on all of the mentioned operating systems.

WebGoat also supports multiple languages. The unit tests and integration tests should be able to handle localisation and user zone settings.

Travis is used to test code that is pushed to GitHub. Everyone with a GitHub account can contribute by creating a fork of WebGoat, then create a branch off of develop in their local repository and making a cross repository pull request. This will trigger the Travis build. 
Pull requests require that a contributor signs an agreement. Otherwise the pull request can never be merged.

## Pre-requisites

* Windows, MacOS, Linux operating system (also used in GitHub Actions build pipelines
* Maven 3.8 or higher
* Java 17 hotspot type
* An IDE will be handy: e.g. Visual Studio Code, Eclipse or IntelliJ. Make sure that the IDE has the extensions to support Lombok.
* (optionally) docker (e.g. Docker Desktop for Windows, MacOS)
* Browser to test manually: Safari, Firefox, Chrome, Edge

## Free ports

When you build or run the application with default settings make sure that the following ports are not in use:
* 8080
* 9001
* 9090

## Building from Maven

    git clone https://github.com/yourgitaccount/WebGoat.git
    cd WebGoat
    git checkout -b yourbranch
    mvn clean install 

## Default components

The Java build results in two ‘executable’ jar files:
* WebGoat in webgoat-server/target
* WebWolf in webwolf/target

## Run WebGoat from generated jar

    java -jar webgoat-server/target/webgoat-server-v8.2.3-SNAPSHOT.jar

This starts WebGoat with the UI on
http://127.0.0.1:8080/WebGoat
And an hsql database on port 9001 which has persistent data stored in .webgoat folder

## Run WebWolf from generated jar

    java -jar webwolf/target/webwolf-v8.2.3-SNAPSHOT.jar

This starts WebWolf with an UI on http://127.0.0.1:9090/WebWolf whixh is connected to the database on port 9001

## First time usage

When you open WebGoat for the first time, you will see the login screen. If you do not have a username and password, then you can use the register function to create a new user. As long as you do not delete the .webgoat folder that username and your results will be present when you use it the next time. Even if you stop and start the application.

## Project structure

At the root level there is a overall parent pom.xml which contains all the references to all components of WebGoat and WebWolf.
Below this level there are a few main folders:
* webgoat-container
  * A maven java project that contains the core or framework of the WebGoat application
  * application-webgoat.properties is the main property file used for Spring Boot
* webgoat-lessons
  * Folder that contains a lot of sub maven project folders, where each folder is a lesson on its own
* webgoat-server
  * Contains the Spring Boot application for WebGoat
  * org.owasp.webgoat.StartWebGoat.java is the main class
* webwolf
  * Contains the Spring Boot application for WebWolf
  * org.owasp.webwolf.WebWolf.java is the main class
  * application-webwolf.properties is the main property file for Spring Boot
* webgoat-integration-tests

## Building your own WebGoat lesson

WebGoat comes with an built-in lesson on how to build your own WebGoat lesson. Make sure you first complete this exercise before you try to add a new lesson.
![Lesson for writing a lesson](https://zubcevicdotcom.files.wordpress.com/2020/11/schermafbeelding-2020-11-23-om-20.53.23.png)

(TODO more instructions will come)
