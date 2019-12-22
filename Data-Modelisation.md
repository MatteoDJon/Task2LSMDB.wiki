![use case Diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/UML_Analysis_Classes.png)

The main entities, realized in the database, represent the classes depicted in the UML Analysis Classes.

**Nation** 
The 'nation' entity has all the statistics, each one expressed through an attribute, the user is interested in.
As in the 'city' entity, we have prefered to use static fields instead of dynamic ones because we imagine that such fields will be update once in a while, when the scraper is executed with the goal of getting the new data to insert.
The attributes are the following:

1. Name
2. positionStatistics
3. serviceStatistics
4. qualityPriceStatistics
5. cleanlinessStatistics
6. averageStatistics

