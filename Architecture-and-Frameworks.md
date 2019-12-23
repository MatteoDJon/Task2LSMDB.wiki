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
Replication provides redundancy and increases data availability. With multiple copies of data on different database servers, replication provides a level of fault tolerance against the loss of a single database server.

The are three kinds of members in a mongo replica-set: primary member, secondary member and arbiter. The primary member is the one that accept the writes operation from the clients, the secondary replicates the datas from the primary and the arbiter does not store datas, but it partecipates only on the voting routine that starts when the primary goes down. 

According to the [Replica Set Deployment Architectures](https://docs.mongodb.com/manual/core/replica-set-architectures/) of the MongoDB documentation, it is important to provide to the replica-set an odd number of members, in order to guarantee the maximum fault tolerance with the same majority quorum.

In order to provides the minimum recommended architecture for a replica set, in the application it is used the recommended ( in the MongoDB documentation ) [Three Member Replica Sets¶](https://docs.mongodb.com/manual/core/replica-set-architecture-three-members/) deployment pattern shown in the figure below. 

![](https://docs.mongodb.com/manual/_images/replica-set-primary-with-two-secondaries.bakedsvg.svg)



### Shard

## PyMongo Framework 



