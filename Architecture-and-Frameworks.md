## Software Architecture
![](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/soft_arch1.png)

On a top level point of view, the application is structured as a one-server multi-client system. The server-side of the application is implemented by a mongodb Database and client-side by an user-application written in python.

At the back-end of the system there is a spider-application, written in python, with the aims of periodically scraping two sites: booking.com and tripadvisor.com, and update, with the informations downloaded by them, the mongodb database.



