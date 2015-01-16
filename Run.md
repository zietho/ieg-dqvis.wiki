## Run the RESTful application (with jar) 

After we have cloned and packaged the project, we can run the application by going into the target folder in a terminal. In the terminal we can use the following command to run the RESTful application: 

`java -jar target/ieg-dqvis-1.0-SNAPSHOT.jar`  

## Run the RESTful application (with IntelliJ)

Alternatively, one can run the main method of the [Application.java](../blob/master/src/main/java/app/Application.java) class with the following parameters:

`server config.yml `

## Start a local webserver because of d3.js 

For the following [reasons](https://github.com/mbostock/d3/wiki) one has to start a web server on which the d3.js and html files are executed.  

> When developing locally, note that your browser may enforce strict permissions for reading files out of the local file system. If you use d3.xhr locally (including d3.json et al.), you must have a local web server...

An easy way to do so is to use a python web server. To run such a web server we open a terminal and go to the directory where the html files reside. Start at the project folder and go down to [src/main/resources](../blob/master/src/main/resources/), where we enter the following command:   

`python -m SimpleHTTPServer 8888 &`

At this time the RESTful server, as well as the web server rendering the d3.js application is running. 
Our application should be now ready to be tested! To finally see the output we only need to open a browser and enter the following adress: 

[http://localhost:8888](http://localhost:8888/)  