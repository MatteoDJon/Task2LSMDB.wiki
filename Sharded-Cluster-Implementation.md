## Introduction

--> qui un introduzione all'implementazione e alla struttura del documento

## Preliminary 

First of all the cluster system is represented by 6 ubuntu 18.04 servers, all with a minimal installation of the operating system. 

The first step was access with the root credential to each machine and create a "sudoer" user to continue the installation in a safe way. Then in order to reinforce the security of each node the root access has been disabled by lock the account using:

```$ sudo passwd -l root```  

The next step, according to the [deploy shard cluster mongo documentation](https://docs.mongodb.com/manual/tutorial/deploy-shard-cluster/) has been change the hostnames of each machine, that came with random one, to a more meaningful and logic one. The operations done on each are:

```$ sudo hostnamectl set-hostname shard-server1```

and editing the /etc/host file to:

```
  127.0.0.1   localhost
  127.0.0.1   shard-server1
  ::1     localhost ip6-localhost ip6-loopback
  ff02::1 ip6-allnodes
  ff02::2 ip6-allrouters 
  XXX.X.X.X  shard-server1
```

where "XXX.X.X.X" is the public server IP. 

Finally on each machine has been installed the last stable version of mongoDb and tested its functionality.

## Security

In order to set an internal membership authentication, mongoDb provides two types of  configuration: x.509 and KeyFile authentication. Since that the x.509 protocol needs a x.509 certificate, it is decided to use the [KeyFile Authentication](https://docs.mongodb.com/manual/core/security-internal-authentication/#keyfiles) protocol.

A set of keys are randomly generated and stored in each node using a file. So all the nodes in the cluster share the same list of keys. Then it is setted the `security.keyFile` configuration on the config mongo file. The client application would use one of the keys stored in the cluster to communicate with the shards. 

This is made in order to easily permit to the administrator of the network to eliminate one of the keys in the key-file on each node, to put offline all the client-applications that use the specific key eliminated.
 
## Diagram
![Sharded Cluster Diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/sharded_cluster_diag.png)

## config server configuration
```
> rs.initiate(
...   {
...     _id: 'conf_repl',
...     configsvr: true,
...     members: [
...       { _id : 0, host : "shard-server4:27019" },
...       { _id : 1, host : "shard-server3:27019" },
...       { _id : 2, host : "shard-server5:27019" }
...     ]
...   }
... )
{
	"ok" : 1,
	"$gleStats" : {
		"lastOpTime" : Timestamp(1578762378, 1),
		"electionId" : ObjectId("000000000000000000000000")
	},
	"lastCommittedOpTime" : Timestamp(0, 0)
}
```