# Introduction 

This is my first visualization project with d3.js and TimeBench.
The goal is to visualize Data Quality problems in overview and detail, where the following three problems are of main concern:
* missing data & missing timestamps
* invalid data
* outliers

# How to run the application?

## Setting Paths
First you need both, a data file and a specification file in order to start up TimeBench. For instance: 
* test.csv (simple csv file)
* spec.xml (how such a file should be structured can be taken from TimeBench demos)
Both files are defined as Strings and can be found in the [HelloWorldApplication.java](https://github.com/zietho/ieg-dqvis/blob/master/src/main/java/helloworld/HelloWorldApplication.java) class. 

`        //set paths for data
        final String data = "src/main/resources/data/01_raw_data_set1_preprocessed_markus.csv";
        final String spec = "src/main/resources/data/spec2.xml";`

## Server
Second, you need to start the HTTP server. The server was built by using the [hello-world introduction](https://dropwizard.github.io/dropwizard/getting-started.html) from the Dropwizzard. The following command kicks-on the server:

`java -jar target/hello-world-0.0.1-SNAPSHOT.jar server hello-world.yml  `

This server automatically loads the data on initialization in the background by using TimeBench, which is then exposed by JAX-RS calls from a client.

## The Client
Our client is an d3.js visualization that queries the data on the server by using d3's built in json GET (CORS) requests. As d3 has to run on a webserver and can not be executed locally, you can use the build in python webserver, by using the following command (as proposed in the [d3 wiki](https://github.com/mbostock/d3/wiki)): 
  
'python -m SimpleHTTPServer 8888 &' 

## PORTS

One last important thing is the following ports, which the server make use of: 
* HTTP/Jetty: 8080
* Python Webserver: 8888

Make sure that both ports are open and not bound to other applications. To check whether a port is currently used, you can use the following terminal command: 

'lsof -i :8080'








