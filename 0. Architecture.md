# The nuts and bolts
D3.js - a javascript based library - is already well known in the field of information visualization. 
A web based tool for visualizing data has many advantages, but when it comes to large data sets, it often lacks the performance when handling large data sets. It often makes no sense to use big csv files that also take long to be loaded by such libraries. Hence, we decided to split the responsibilities and tasks between a client and the server. A classical approach, you would say. In our case we use D3.js to only visualize the data,[Dropwizzard](https://dropwizard.github.io/dropwizard/) (Jetty, Jersey and Jackson) as a web server to process and forward data requests and TimeBench to actually load and transform the data. In order to transform the data we use TimeBench, a library made available by the [Information Engineering Group](http://www.cvast.tuwien.ac.at/) at the Vienna University of Technolog.

# A RESTful Architecture

**D3.js** >< **Dropwizzard (Jetty)** >< **TimeBench**
 
  
    