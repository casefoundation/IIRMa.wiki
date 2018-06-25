# Table of Contents

1. [About](#about)
1. [Technical Overview](#technical-overview)
1. Getting Started
   1. [Setup](Setup)
   1. [Deployment](Deployment)
1. Platform in Detail
   1. Back End
      1. [Data Flow](Back-End-Data-Flow)
      1. [Database Schemas](Schemas)
      1. [Creating New Data Sources](Creating-New-Data-Sources)
   1. Front End
      1. [Data Flow](Front-End-Data-Flow)
      1. [Caching](Front-End-Caching)

# About

In 2017, the we launched the Impacting Investing Network Map to showcase “who is active and what have they done?” in the realm of impact investing. The Network Map demonstrates the publicly available transactions between investors and companies within impact investing. We believe that by bringing the connections between actors to life – looking specifically at the investments that connect them – we can foster a better understanding of the size, breadth, depth and, importantly, the enormous potential of this field.

We're excited to be bringing the power of the Network Map to everyone by open sourcing the code powering it. Now, other impact investing communities - or anyone wishing to visualize transnational relationships like investing - may use our open source code base to build their visualization.

# Technical Overview

![Network Map Logical Diagram](https://raw.githubusercontent.com/casefoundation/NetworkMap/master/doc/overview.png?token=AAK8i3SqeCrmFQW2e_B-rI5jzapQpEX_ks5bOh7RwA%3D%3D)

The Network Map project consists of two distinct parts: 

* **The back end**, powered by the Laravel framework, collects impact investment information from various data sources and merges those data sets into one schema stored in a Neo4j database. The back end also relies on MySQL for storing a user database and metadata and a Redis database for caching. 
* **The front end**, powered by WordPress, houses the visualization. The visualization itself runs in React and uses Sigma.js to render the many thousand nodes shown in the original Network Map. WordPress requires a MySQL database to function.

Included in this wiki are articles that detail how the Network Map functions, how to set up a local copy of the code, and suggestions for how to set up a production system.

