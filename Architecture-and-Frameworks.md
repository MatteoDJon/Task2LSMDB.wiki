## Software Architecture

![](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/soft_arch1.png)

On a top level point of view, the application is structured as a one-server multi-client system. The server-side of the application is implemented by a mongodb Database and client-side by an user-application written in Python.

At the back-end of the system there is a spider-application, written in Python, which aims to periodically scrape two sites (booking.com and tripadvisor.com) and update, with the informations downloaded from them, the mongodb database.

The client-server paradigma, used in this system, hides, to the client part of the application, the structure of the server-side, implemented by mongo. The framework that the client uses to interact with mongos is PyMongo ( python 3.7 ) and the overall database is implemented by a cluster of mongo-shards. 

The overall schema of the application is shown in the figure below.

![](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/soft_arch2.png)

The structure of this document consists in two part: 

* MongoDB Database Implementation
* PyMongo Framework

In the first one is shown the structure's implementation of the database, explaining the shards and replica system adopted, moreover it is shown even the key-system used in this application on mongoDB; in the last one it is illustrated the PyMongo library from python 3.7 that consists on a driver to interact with mongos.

## MongoDB Database Implementation
The database system is implemented by a cluster of shards everyone with their own replica-set. In the first part of this section is explained the replica-set system and in the second one the shard method.

Before starting with the database implementation it is important to notice that, following this [Best Practices](https://www.engineyard.com/blog/mongodb-best-practices), the mongoDB [journaling](https://docs.mongodb.com/manual/core/journaling/) method is turned on by default in order to to facilitate crash recovery and node durability.  

### Replication
Replication provides redundancy and increases data availability. With multiple copies of data on different database servers, replication provides a level of fault tolerance against the loss of a single database server.

The are three kinds of members in a mongo replica-set: primary member, secondary member and arbiter. The primary member is the one that accept the writes operation from the clients, the secondary replicates the datas from the primary and the arbiter does not store datas, but it partecipates only on the voting routine that starts when the primary goes down. 

According to the [Replica Set Deployment Architectures](https://docs.mongodb.com/manual/core/replica-set-architectures/) of the MongoDB documentation, it is important to provide to the replica-set an odd number of members, in order to guarantee the maximum fault tolerance with the same majority quorum.

In order to provides the minimum recommended architecture for a replica set, in the application it is used the recommended ( in the MongoDB documentation ) [Three Member Replica Sets](https://docs.mongodb.com/manual/core/replica-set-architecture-three-members/) deployment pattern shown in the figure below. 

![](https://docs.mongodb.com/manual/_images/replica-set-primary-with-two-secondaries.bakedsvg.svg)

Finally, since the database is updated with new datas once in a while by the spider, and the clients only access the database for reading ( the admin-login represents a rare exception in terms of frequency for the overall clients applications ), according to the Replica Sets Deployment Architectures documentation:

> In a deployment with very high read traffic, you can improve read throughput by distributing reads to secondary members.

So, according to the [Read Preference](https://docs.mongodb.com/manual/core/read-preference/) documentation, the preference is setup on "[nearest](https://docs.mongodb.com/manual/reference/read-preference/#nearest)", because: in case that the spider is writing on the primary member, the traffic on the primary would be very high, so the nearest preference would select the secondary members, in other cases there is no reason why primary or secondary members are different for the client application.

Note that this condition influences the consistency of the datas retrieved by clients: in case that the spider is writing, when clients query for datas, the data retrieved would not be the same on the primary, because MongoDB provides an [Asynchronous Replication](https://docs.mongodb.com/manual/replication/#asynchronous-replication). Since that it is a "once in a while" spider-inserting-routine, it is supposed that clients would not notice the difference.        

### Sharding
Sharding is a method for distributing data across multiple machines. A MongoDB sharded cluster consists of the following members:

* shard: Each shard contains a subset of the sharded data. Each shard can be deployed as a replica set.
* mongos: The mongos acts as a query router, providing an interface between client applications and the sharded cluster.
* config servers: Config servers store metadata and configuration settings for the cluster. 

First of all it is needed to choose which collections the database need to shard and after that what could be the sharded-key.

#### Shard-Key
The most important collections in the database in terms of data dimension is the "Hotel".

For this reason it would be important to shard datas from this collection. A possibile criteria to divide datas in shards would be represented by the **Nation** propriety of the collection "Hotel", since that both tripadvisor.com and booking.com provide datas equally distributed from nations.

That's solution has been adopted in the application, in fact  **the datas have been sharded using the shard-key "Nation"**.

The system will provides a primary shard, in which there are stored all the collection not sharded ( User ) and a part of the collection sharded by nation, and on the other cluster-nodes the sharded datas spread by nation, namely the collection Hotel. 

![](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/soft_arch3.png)

#### Sharding Strategy
According to mongoDb [documentation](https://docs.mongodb.com/manual/sharding/#sharding-strategy) it is necessary to choose a shard strategy among those offered by mongo.

Since that the **shard key evaluated for this project is the identifier of the "Nation" collection**, it is more adaptable for this purpose the Hashed-Sharding strategy. 

Now this solution create a lot of problems when performing read-operation that are not strongly correlated with the shard-key. In this case the mongos query-router has to answer for the information to each shard in the cluster.

Considering the Use-Case Diagram there are 3 case in which user answer for informations that are stored in the collection Hotel, even if he doesn't know the his nation:
* When he wants to find a Hotel directly by his name
* When he wants to find the list of the nations present in the database
* When he wants to find a reviewer ( seeing all of his reviews )

For the first one it is really un-likely that a user asks for an hotel that he doesn't have already seen using the statistics/analytics command. In this case it would be enough that the client-side application caches in memory a list of a Hotel-Nation, when it shows the hotels in a city or in a nation to the user, and, using that information, ask to the correct shard when the user want to find a specific hotel.

For the second one it could be useful to store the informations about the nation's name and the nation's identifier ( shard-key ) in the primary shard. Doing this, when the client want to read all the nations stored in the database, the system could simply answer from one shard with the nation name and the shard-key. So the client application can store this information in memory and reused it whenever it wants because it is supposed that it would not change frequently in the database.

The new collection "Nation" could simply be:
```
{
    name: "Italy"
    id: 478998765
}
```
     
For the last one it could be enough to store the information about in which Nation every reviewer made their reviews. A possibile solution could be modify the Nation collection create before inserting a list of reviewer: 

```
{
    name: "Italy"
    id: 478998765
    reviewer: ["GuidoGagl", "MatteDJon"]
}
```

Note that it is likely that reviewer made the most of their review for the nation in which they live. So it is probable that this information could be not repeated a lot between the documents of this collection. Furthermore in order to optimize this operation it could be possibile to provide an indexing system for the users using mongo. 
  
## PyMongo Framework 

PyMongo is a Python distribution containing tools for working with MongoDB. In our application it has been decided to use it to connect and interact with the database.

On the client side, the interaction with the db has been totally masked by a middleware class that will provide to the application all the needed functions to execute every operation.
In the same way, the middleware class will call the needed functions provided by the backend class, called "Connect", the one in charge of operatating directly on the db.

First of all, the "Connect" class will create a connection to a mongos instance,that will act as a query router, directly in contact with the needed shard. As suggested by the best mongo practice, the connection between the query router and the mongo client istance will be opened at the beginning, stored into a variable, and then closed at the end.

```
def open_connection()

	client = MongoClient('mongodb://localhost:27017/')
```

The backend class will also provide the needed function to execute the CRUD operations:

**Insert Operation**

```
def insert(entity, *values)
	db = client.test_database
	data={}
	index=0
	if(entity=="Hotel"):
		Attributes = hotelAttributes
		collection = db.hotel
	elif(entity=="Reviewer"):
		Attributes = reviewerAttributes
		collection = db.review
	. . . .

	for attribute in Attributes:
		data[attribute]=values[index]
		index+=1
	collection.insert_one(data)
```
	
**Read Operation**

```
def read(entity, attribute, value)
	db=client.test_database
	if(entity=="Hotel"): 
		objectToReturn=db.hotels.find_one({attribute:value})
	elif(entity=="Reviewerer"):
		objectToReturn=db.review.find_one({attribute:value})

	. . . . .

	return objectToReturn
```

**Update Operation**

```
def update(entity,attribute,value)
	db=client.test_database
	if(entity=="Hotel"):
		db.hotels.update_one({"_id":ObjectID(value)},{attribute:newValue})
	elif(entity=="Reviewer"):
		db.reviewer.update_one({"_id":ObjectID(value)},{attribute:Value})

	. . . . . . .
```

**Delete Operation**

```
def delete(entity,value)

	db=client.test_database
	if(entity=="Hotel"):
		db.hotels.delete({"_id":ObjectId(value)}
	elif(entity=="Review"):
		. . . . . ..
```
