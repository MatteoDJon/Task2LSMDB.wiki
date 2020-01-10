In this document is detailed the UML diagram of Use Case of the application. In order to make the diagram more readable the document is divided in 3 section:
* Diagram of Use Case of Generic User
  * Diagram of Use Case of Administrator
* Diagram of Use Case of Spider

In all the sections is shown the specific UML Diagram per user and documented it with its description.

## UML Diagram of Use Case of the Generic User
![archetture diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/uml_generic_user.png)

First of all the application has 3 types of user: **Generic User**, **Administrator** and **Spider**. The Generic User represent a generalisation of the Administrator in order to allow him to perform the same operations of the Generic User and other personal operations.

The operations permitted to the Generic User are:
1. **Browse Nations**: the user can view the list of the nations present in the database. Then he/she can ask several operations: 
   1. View a specific Nation analytics or statistic. 
   2. If the user is the **administrator** he/she can delete one nation, note that a nation delete involves the delete of all the cities connected to that nation. 
   3. Browse the list of the cities in the database. Once they are shown the user can now perform others operations like: show analytics or statistic of a specific city and, if the user is the administrator delete a specific city.

Every time the user ask for statistic or analytics, it is shown a list of the corresponding hotels ( of the city or the nation involved ). 

Note that if the user delete a specific nation, this operation on cascade delete all the cities, the hotels and the review in that nation. The same reasoning can be done for a city deletion.
 
2. **Find Hotel**: the user can search for a specific hotel by searching with its name; if it's present in the system, it will be shown with all the informations and all of the written reviews about it. With every review is also shown the name of the reviewer that created it. If the user is the **administrator** he/she can even delete an hotel or a review after he has seen it. Note that an hotel deletion involves the deletion of all of his reviews.

3. **Find Reviewer**: the user can search for a specific reviewer by searching with its username; if it's present in the system, it will be shown with all of the reviews that it writes. If the user is an administrator he/she can also delete the reviewer. Note that the reviewer deletion involves even all of his/her reviews.

4. **Read command list**: the user can read the list of the commands available to be executable.

### UML Diagram of Use Case of the Administrator

The administrator is generalized by the "Generic User", so it has all of its use cases.

Furthermore it has even his/her specific use case:

1. **Login/Logout**: the admin can confirm its identity by logging in with his credentials, namely username and password. The system allows also the admin to perform a Logout operation.

2. **Find User**: The administrator can find the other user's informations ( username and password of him and the spider ) and can update them if it's necessary.
 
## UML Diagram of Use Case of the Spider
![archetture diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/uml_use_case_spider.png)

The spider user has in charge of scraping datas from tripadvisor.com and booking.com and updating the system with all of the new informations. Since that the system allows him to perform this operations:

1. **Login/Logout**: the spider can confirm its identity by logging in with his credentials, namely username and password. The system allows also the spider to perform a Logout operation.

2. **Scrape Datas**: the spider can scrape periodically datas from the sites in order to update the system.

3. **Insert Hotel**: the spider has to insert the new hotels into the system if they are not present yet.

4. **Insert Review**: the spider has to insert the new reviews into the system if they are not present yet.

Note: the spider doesn't have to perform an insert for the nations and the cities because this information it's handled directly by the system.