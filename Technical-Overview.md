![Network Map Logical Diagram](https://github.com/casefoundation/NetworkMap/blob/master/doc/overview.png)

The Network Map project consists of two distinct parts: 

* **The back end**, powered by the Laravel framework, collects impact investment information from various data sources and merges those data sets into one schema stored in a Neo4j database. The back end also relies on MySQL for storing a user database and metadata and a Redis database for caching. 
* **The front end**, powered by WordPress, houses the visualization. The visualization itself runs in React and uses Sigma.js to render the many thousand nodes shown in the original Network Map. WordPress requires a MySQL database to function.

Included in this wiki are articles that detail how the Network Map functions, how to set up a local copy of the code, and suggestions for how to set up a production system.

