![use case Diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/UML_Analysis_Classes.png)

The main entities, realized in the database, represent the classes depicted in the UML Analysis Classes.

**Nation** 
The 'nation' entity has all the statistics, each one expressed through an attribute, the user is interested in.
In the project it is prefered to use, even if the attributes regarding the statistics can be computed run-time, static fields for optimisation reason, because we imagine that such fields will be update once in a while, when the scraper is executed with the goal of getting the new data to insert.
The attributes are the following:

- Name
- positionStatistics
- serviceStatistics
- qualityPriceStatistics
- cleanlinessStatistics
- averageStatistics

**City**

The 'city' entity, for the same reasons of the 'nation' entity, has as much static fields as the number of statistics the user is interested in reading.
The attribute are the following:


