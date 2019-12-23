## Software Architecture

![](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/soft_arch1.png)

On a top level point of view, the application is structured as a one-server multi-client system. The server-side of the application is implemented by a mongodb Database and client-side by an user-application written in python.

At the back-end of the system there is a spider-application, written in python, with the aims of periodically scraping two sites: booking.com and tripadvisor.com, and update, with the informations downloaded by them, the mongodb database.

The client-server paradigma, used in this system, hides to the client part of the application the structure of the server-side, implemented by mongo. The framework that the client uses to interact with mongos is PyMongo ( python 3.7 ) and the overall database is implemented by a cluster of mongo-shards. 

The overall schema of the application is shown in the figure below.

![](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/soft_arch2.png)

The structure of this document consists in two part: 

* MongoDB Database Implementation
* PyMongo Framework

in the first ones is shown the structure's implementation of the database, explaining the shards and replica system adopted, moreover it is shown even the key-system used in this application on mongoDB; in the last ones it is illustrated the PyMongo library from python 3.7 that consist on a driver to interact with mongos.

## MongoDB Database Implementation
The database system is implemented by a cluster of shards everyone with replica-set. In the first part of this section is exploited the replica-set system and in the second one the shard method.

### Replica

### Shard

## PyMongo Framework 



