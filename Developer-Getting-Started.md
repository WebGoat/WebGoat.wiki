# Developer Getting Started Guide

This page is for tips and tricks for developers who want to build WebGoat themselves and think about contributing to WebGoat.

## Basic understanding

Development and test of WebGoat can be done on Microsoft Windows, Apple MacOS or a Linux based OS.
WebGoat is finally packaged and released as Java jar files and docker containers on Docker Hub. The end result should be runnable on all of the mentioned operating systems.

WebGoat also supports multiple languages. The unit tests and integration tests should be able to handle localisation and user zone settings.

Travis is used to test code that is pushed to GitHub. Everyone with a GitHub account can contribute by creating a fork of WebGoat, then create a branch off of develop in their local repository and making a cross repository pull request. This will trigger the Travis build. 
Pull requests require that a contributor signs an agreement. Otherwise the pull request can never be merged.

## Pre-requisites

* Windows, MacOS, Linux operating system
* Maven 3.5 or higher
* Java 11 up to Java 13 (which are both tested in the Travis build)
* An IDE will be handy: e.g. Visual Studio Code, Eclipse or IntelliJ. Make sure that the IDE has the extensions to support Lombok.
* (optionally) docker (e.g. Docker Desktop for Windows, MacOS)
* Browser to test manually: Safari, Firefox, Chrome, Edge

## Building from Maven

mvn clean install 

(TODO more instructions will come)
