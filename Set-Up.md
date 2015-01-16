# How to run this application? 

To run the whole application it requires to do the following four steps.

## Clone the project to your PC

The first step to run the application is to clone the project from github to your PC, which can be done by using the following command: 

`git clone https://github.com/zietho/ieg-dqvis.git`

As all dependencies have been "mavenized" and are now available under the [mvn-repository](https://github.com/zietho/mvn), there is no need to add any additional libraries.
After successfully cloning the project to your machine, the project is ready to be packaged.  

## Package the project

In order to generate the fat .jar file we first need to package it with maven. For this, go to the folder where the previously cloned git repository resides and execute `mvn package` to generate the .jar file within the target folder of the maven folder structure.

## Run the RESTful application (with jar) 

After we have cloned and packaged the project, we can run the application by going into the target folder in a terminal. In the terminal we can use the following command to run the RESTful application: 

`java -jar target/ieg-dqvis-1.0-SNAPSHOT.jar`  

## Run the RESTful application (with IntelliJ)

Alternatively, one can run the main method of the [Application.java](../blob/master/src/main/java/app/Application.java) class with the following parameters:

`server config.yml `

## Start a local webserver because of d3.js 

For the following [reasons](https://github.com/mbostock/d3/wiki) one has to start a web server on which the d3.js and html files are executed.  

> When developing locally, note that your browser may enforce strict permissions for reading files out of the local file system. If you use d3.xhr locally (including d3.json et al.), you must have a local web server...

An easy way to do so is to use a python web server. To run such a web server we open a terminal and go to the directory where the html files reside. In our case we start at the folder where the project was initially put and then go to [src/main/resources](../blob/src/main/resources/), where we enter the following command:   

`python -m SimpleHTTPServer 8888 &`