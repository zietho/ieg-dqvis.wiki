# How to run this application? 

To run the whole application it requires to do the following four steps.

## Clone the project to your PC

The first step to run the application is to clone the project from github to your PC, which can be done by using `git clone https://github.com/zietho/ieg-dqvis.git`. As all dependencies have been "mavenized" and are now available under my github project "mvn", there is no need to add any libraries. Moreover, after cloning the project there is the following two essential things to get the application running:

## Start a local webserver because of d3.js 

For the following [reasons](https://github.com/mbostock/d3/wiki) one has to start a web server: 

> When developing locally, note that your browser may enforce strict permissions for reading files out of the local file system. If you use d3.xhr locally (including d3.json et al.), you must have a local web server...

An easy way to run a webserver is to run a python web server:

`python -m SimpleHTTPServer 8888 &`

## Package the project

Go to the folder where the cloned git repository resides and use `mvn package` to prepare the project for execution.
  
## Run the RESTful application. 

In the same folder, where the git repository resides, one can run the application by using the following command: 

` java -jar target/ieg-dqvis-1.0-SNAPSHOT.jar`