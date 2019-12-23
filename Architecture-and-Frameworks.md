## Software Architecture
![](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/soft_arch1.png)

On a top level point of view, the application is structured as a one-server multi-client system. The server-side of the application is implemented by a mongodb Database and client-side by an user-application written in python.

At the back-end of the system there is a spider-application, written in python, with the aims of periodically scraping two sites: booking.com and tripadvisor.com, and update, with the informations downloaded by them, the mongodb database.

The client-server paradigma, used in this system, hides to the client part of the application the structure of the server-side, implemented by mongo. The framework that the client uses to interact with mongos is PyMongo ( python 3.7 ) and the overall database is implemented by a cluster of mongo-shards. The overall schema of the application is shown in the figure below.
![](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/soft_arch2.png)

 



