# Table of Contents

1. [About](#about)
1. [Technical Overview](#technical-overview)
1. How to Use This (Non-technical)
1. Technical Details
   1. Getting Started
      1. [Setup](Setup)
      1. [Deployment](Deployment)
   1. Back End
      1. [Data Flow](Back-End-Data-Flow)
      1. [Database Schemas](Schemas)
      1. [Creating New Data Sources](Creating-New-Data-Sources)
   1. Front End
      1. [Data Flow](Front-End-Data-Flow)
      1. [Caching](Front-End-Caching)

# About

The Case Foundation developed the Impact Investing Network Map, with
data partners Impact Space and CrunchBase, to present the best publicly
available data on impact investments to better inform the sector. We
believe that bringing the connections between investors and companies to
life will foster a better understanding of the size, breadth and depth
of the impact investing ecosystem. Since launching the Impact Investing
Network Map, we have gathered feedback from many users and have
repeatedly heard interest in applying the visualization and lessons
learned to other projects and sources of data.

We are excited to announce that we are open sourcing the code of the
Impact Investing Network Map, for others to repurpose and reimagine our
product for their own new projects. The code powering the relationship
map visualization, filtering options and insights section will be open
and free to use on the Case Foundation's GitHub account, as the
\*Relationship Map Visualization. While the basis of our original Impact
Investing Network Map was to display historical direct investments made
into companies by investors using publicly available data, with the open
source \*Relationship Map Visualization, users can

-   apply their own dataset for projects like visualizing local impact
    investment activity;
-   update the code with new functions, filters, and visualization
    features; or
-   even apply the code for a purpose outside of Impact Investing.

# Technical Overview

![Network Map Logical Diagram](https://github.com/casefoundation/NetworkMap/blob/master/doc/overview.png)

The Network Map project consists of two distinct parts: 

* **The back end**, powered by the Laravel framework, collects impact investment information from various data sources and merges those data sets into one schema stored in a Neo4j database. The back end also relies on MySQL for storing a user database and metadata and a Redis database for caching. 
* **The front end**, powered by WordPress, houses the visualization. The visualization itself runs in React and uses Sigma.js to render the many thousand nodes shown in the original Network Map. WordPress requires a MySQL database to function.

Included in this wiki are articles that detail how the Network Map functions, how to set up a local copy of the code, and suggestions for how to set up a production system.

