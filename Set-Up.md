# How to run this application? 

To run the whole application it requires to do the following four steps.

## Clone the project to your PC

The first step to run the application is to clone the project from github to your PC, which can be done by using the following command: 

`git clone https://github.com/zietho/ieg-dqvis.git`

As all dependencies have been "mavenized" and are now available under the [mvn-repository](https://github.com/zietho/mvn), there is no need to add any additional libraries.
After successfully cloning the project to your machine, the project is ready to be packaged.  

## Package the project

In order to generate the fat .jar file we first need to package it with maven. For this, go to the folder where the previously cloned git repository resides and execute `mvn package` to generate the .jar file within the target folder of the maven folder structure.