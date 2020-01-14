## Introduction
The sharded cluster implementation has been provided following the "[deploy sharded cluster](https://docs.mongodb.com/manual/tutorial/deploy-shard-cluster/)" mongodb documentation.

A diagram of the overall architecture is shown below. 
![Sharded Cluster Diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/sharded_cluster_diag.png)

The components of the sharded cluster are:
* the config server with 2 replicas.
* the shards, each of which have it own replica-set composed by 2 replicas.
* the mongos query router

The mongos query router is not properly a member of the shard cluster since that, in this implementation it is preferred to store it in each application server as it is the most common practice with [https://docs.mongodb.com/manual/core/sharded-cluster-query-router/](mongos).  

The cluster is implemented by 6 servers organised as a ring. Each server stores one shard an 2 replicas of its neighbours server. The config server is located and replicated in the cluster on the same machines that stores the shard. So 3 nodes of the cluster store one shard, 2 replicas and one config server. Since that mongos query routers caches the information provided by the config server this would not make heavy the performance of this servers.
  
## Preliminary 

First of all the cluster system is represented by 6 ubuntu 18.04 servers, all with a minimal installation of the operating system. 

The first step was access with the root credential to each machine and create a "sudoer" user to continue the installation in a safe way. Then in order to reinforce the security of each node the root access has been disabled by lock the account using:

```
$ sudo passwd -l root
```  

The next step, according to the [deploy shard cluster mongo documentation](https://docs.mongodb.com/manual/tutorial/deploy-shard-cluster/) has been change the hostnames of each machine, that came with random one, to a more meaningful and logic one. The hosts names chosen each node are `shard-server%` where % indicates the ID of each node ( from 1 to 6 ). 

The operations done on each are:

```
$ sudo hostnamectl set-hostname shard-server%
```

and editing the /etc/host file to:

```
  127.0.0.1   localhost
  127.0.0.1   shard-server%
  ::1     localhost ip6-localhost ip6-loopback
  ff02::1 ip6-allnodes
  ff02::2 ip6-allrouters 
  XXX.X.X.X  shard-server%
```

where "XXX.X.X.X" is the public server IP. 

Finally on each machine has been installed the last stable version of mongoDb and tested its functionality.

## Security

In order to set an internal membership authentication, mongoDb provides two types of  configuration: x.509 and KeyFile authentication. Since that the x.509 protocol needs a x.509 certificate, it is decided to use the [KeyFile Authentication](https://docs.mongodb.com/manual/core/security-internal-authentication/#keyfiles) protocol.

A set of keys are randomly generated and stored in each node using a file. So all the nodes in the cluster share the same list of keys. Then it is settled the `security.keyFile` configuration on the config mongo file. The client application would use one of the keys stored in the cluster to communicate with the shards. 

This is made in order to easily permit to the administrator of the network to put offline all the client-applications ( specifically the mongos on each application server ) that use a specific key, simply eliminating this key in the key-file on each node.

In each nodes of the cluster has been created a file /home/guido/keyFile.txt with privileges '0400' and ownership and group 'mongodb' in order be read from the config server process.
 
## Config server configuration
In order to configure the config-server and its replica-set composed by 3-member, 3 nodes has been choosed: shard-server5, shar-server4 and shard-server3.

Each of the servers need to have the 'view' of all the cluster hostname, so the /etc/hosts file has been changed to store this information.

Then it is edited the configuration file of the mongod service '/etc/mongodb.conf' with the information about the port, in which the server has to listen, the replica-set name, and the role of the process. The information added are shown below:

```
security:
 keyFile: /home/guido/keyFile.txt
sharding:
  clusterRole: configsvr
replication:
  replSetName: config_repl
net:
  bindIp: 0.0.0.0
  port: 27019
```

Note that the bindIp is set to 0.0.0.0 in order to accept all the connections on the port and the security keyFile option is set on the absolute path of the file containing the keys for the internal member authentification. 

On each node the mongod service has been ran with the command:

```
$ sudo service mongod start
```

Finally it is started a 'mongo' instance connecting to one of the 3 hosts and port 27019 and run the rs.initiate() method providing the structure of the replica-set as shown below.  

```
> rs.initiate(
{
     _id: 'conf_repl',
     configsvr: true,
     members: [
       { _id : 0, host : "shard-server4:27019" },
       { _id : 1, host : "shard-server3:27019" },
       { _id : 2, host : "shard-server5:27019" }
     ]
   }
)
```

The server answered with the code below

```
{
"ok" : 1,
"$gleStats" : {
	"lastOpTime" : Timestamp(1578762378, 1),
	"electionId" : ObjectId("000000000000000000000000")
},
"lastCommittedOpTime" : Timestamp(0, 0)
}
```

## Shards implementation

Since that each shard needs to provides 1 process for the shard and 2 process for the replicas, in every of that has been installed 3 instances of mongod service.

This has been done triplicating the configuration file '/etc/mongo.conf' creating a new database path and a new log folder for each of the instances. Finally has been added even the ubuntu services that starts the mongod process with the correct configuration path. All the files and the folders created has been set to 'mongodb' owner and 'mongodb' group. 

So it is possibile now start the instances with the following command:

```
$ sudo service mongod start
$ sudo service mongod2 start
$ sudo service mongod3 start
```

Note that on the shard-server3, shard-server4 and shard-server5 the default service "mongod" has been yet used by the config_server, so in this nodes has been added another service "mongod1".

On each server has been edited the configuration file of each of the process that has to been started, setting the role of the process ( sharding ) the shard replica-set name and the listen port listen-port. In each servers the configuration files appear as below.

```
## mongodb.conf or mongodb1.conf
systemLog:
    path: /var/log/mongodb/mongod.log  # or /var/log/mongodb1/mongod.log
storage:
    dbPath: /var/lib/mongodb ## or /var/lib/mongodb1
security:
    keyFile: /home/guido/keyFile.txt
sharding:
    clusterRole: shardsvr
replication:
    replSetName: repl_shard-server%
net:
    bindIp: 0.0.0.0
    port: 27017

## mongodb2.conf
systemLog:
    path: /var/log/mongodb2/mongod.log  
storage:
    dbPath: /var/lib/mongodb2
security:
    keyFile: /home/guido/keyFile.txt
sharding:
    clusterRole: shardsvr
replication:
    replSetName: repl_shard-server(%+1) # it is the replica of the next neighboor in the ring
net:
    bindIp: 0.0.0.0
    port: 27018 # listen to the successive port

## mongodb3.conf
systemLog:
    path: /var/log/mongodb3/mongod.log  
storage:
    dbPath: /var/lib/mongodb3
security:
    keyFile: /home/guido/keyFile.txt
sharding:
    clusterRole: shardsvr
replication:
    replSetName: repl_shard-server(%-1) # it is the replica of the previous neighboor in the ring
net:
    bindIp: 0.0.0.0
    port: 27016 # listen to the previous port
``` 

Finally for each replica-set has been started a "mongo" process to initialise the replica-set running:

```
> rs.initiate(
{
     _id: 'repl_shard_server%',
     shardsvr: true,
     members: [
       { _id : 0, host : "shard-server%:27017" },
       { _id : 1, host : "shard-server(%+1):27016" },
       { _id : 2, host : "shard-server(%-1):27018" }
     ]
   }
)
```
## Mongos implementation
First of all has been added a 'mongos.conf' file to configure the start of the mongos application, the file include: the keyFile.txt path, the port ( 27020 ) and the config_server replica-set information.

```
security:
 keyFile: /home/guido/keyFile.txt
sharding:
 configDB: conf_repl/shard-server4:27019,shard-server3:27019,shard-server5:27019
net:
 bindIp: 0.0.0.0
 port: 27020
```

Then has been start the process using:

```
$ mongos --config /home/guido/mongos.conf
```

Using a mongo-shell connected to the query router, it is, in the first time, created all the users (AdminUser and ClusterAdmin ) necessary to handle the cluster, and then finally shard the database and its collection.

First there is create an user to handle the creation of other users (AdminUser):

```
> db.getSiblingDB("admin").createUser(
  {
    user: "siteUserAdmin",
    pwd:  ************,     
    roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
  }
)
```
Then it is opened another mongo session with the "siteUserAdmin" credentials and create the clusterAdmin user:

```
> db.getSiblingDB("admin").createUser(
  {
    "user" : "clusterAdmin",
    "pwd" : *************,
     roles: [ { "role" : "clusterAdmin", "db" : "admin" } ]
  }
)
```
Next there are created the users of the application the application

```
> db.createUser(
  {
    "user" : "application",
    "pwd" : *************,
     roles: [ { "role" : "read", "db" : "db" } ]
  }
)

> db.createUser(
  {
    "user" : "spider",
    "pwd" : *************,
     roles: [ { "role" : "readWrite", "db" : "db" } ]
  }
)
```

Finally it is opened another mongo shell with clusterAdmin authentication and the are added each shard and replicas to the cluster, after that sharding is enabled and sharding is setted.

```
> sh.addShard( "repl_shard-server1/shard-server1:27017,shard-server2:27016,shard-server6:27018")
> sh.addShard( "repl_shard-server2/shard-server2:27017,shard-server3:27016,shard-server1:27018")
> sh.addShard( "repl_shard-server3/shard-server3:27017,shard-server4:27016,shard-server2:27018")
> sh.addShard( "repl_shard-server4/shard-server4:27017,shard-server5:27016,shard-server3:27018")
> sh.addShard( "repl_shard-server5/shard-server5:27017,shard-server6:27016,shard-server4:27018")
> sh.addShard( "repl_shard-server6/shard-server6:27017,shard-server1:27016,shard-server5:27018")

> sh.enableSharding("db")

> sh.shardCollection("db.hotel", { nation : 1 } )
```



