# Introduction 

This is my first visualization project with d3.js and TimeBench.
The goal is to visualize Data Quality problems in overview and detail, where the following three problems are of main concern:
* missing data & missing timestamps
* invalid data
* outliers

# How to run the application?

First you need both, a data file and a specification file in order to start up TimeBench. For instance: 
* test.csv (simple csv file)
* spec.xml (how such a file should be structured can be taken from TimeBench demos)
Both files are defined as Strings and can be found in the HellowWorldApplication.java class: https://github.com/zietho/ieg-dqvis/blob/master/src/main/java/helloworld/HelloWorldApplication.java

Second, you need to start the HTTP server by using the following commandline command:
`java -jar target/hello-world-0.0.1-SNAPSHOT.jar server hello-world.yml  `

The server was built according the hello-world example from the Dropwizzard introduction, which can be found here: https://dropwizard.github.io/dropwizard/getting-started.html





