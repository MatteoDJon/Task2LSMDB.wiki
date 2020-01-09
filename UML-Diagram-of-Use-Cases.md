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
   2. If it is an administrator he/she can delete one nation, note that a nation delete involves the delete of all the cities connected to that nation. 
   3. Browse the list of the cities in the database. Once they are shown the user can now perform others operations like:
      1.   



1. **Read statistics**: the user can read the statistics of a nation or a city that has to be specified at run-time. The **statistics** are described as: the number of hotels ( in a specified city or nation ) which specific rating of an attribute is included in 3 ranges: _Positive_, _Medium_ and _Negative_. The rating attributes are: _position_, _cleanliness_, _quality/price_, _service_ and _average vote_.

2. **Read analytics**: the user can read the analytics of a nation or a city that has to be specified at run-time. The analytics are defined as: the average rating vote from the reviews month by month of the current year and also a scoreboard from the most appreciated to the less one hotel attributes of the city or the nation selected.

3. **Find Hotel**: the user can search for a specific hotel by searching with its name; if it's present in the system, it will be shown with all the informations and all of the written reviews about it. With every review is also shown the name of the reviewer that created it.

4. **Find Reviewer**: the user can search for a specific reviewer by searching with its username; if it's present in the system, it will be shown with all of the reviews that it writes.

5. **Read command list**: the user can read the list of the commands available to be executable.

### UML Diagram of Use Case of the Administrator

The administrator is generalized by the "Generic User", so it has all of its use cases. In addition **the admin has the right to perform exclusive operations during the workflow of the generic user**, such as delete the entites that the application shows. 

The administrator user has the right to delete every entity in the system and to handle the users ( administrator and spider ) informations, since that the system allows him to perform this operations:

1. **Login/Logout**: the admin can confirm its identity by logging in with his credentials, namely username and password. The system allows also the admin to perform a Logout operation.

2. **Delete Nation**: the admin can delete a Nation from the system; doing this the system has to delete all of the cities associated with the nation deleted and, on cascade, all the hotels and all the reviews.

3. **Delete City**: the admin can delete a City from the system; doing this the system has to delete all of the hotels associated with the city deleted and, on cascade, all the reviews.

4. **Delete Hotel**: the admin can delete a Hotel from the system; doing this the system has to delete all of the reviews associated with the hotel deleted.

5. **Delete Reviewer**: the admin can delete a Reviewer from the system; doing this the system has to delete all of the reviews associated with the reviewer deleted.

6. **Delete Review**: the admin can delete a Review from the system.

7. **Find User**: The administrator can find the other user's informations ( username and password of him and the spider ) and can update them if it's necessary.
 
## UML Diagram of Use Case of the Spider
![archetture diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/uml_use_case_spider.png)

The spider user has in charge of scraping datas from tripadvisor.com and booking.com and updating the system with all of the new informations. Since that the system allows him to perform this operations:

1. **Login/Logout**: the spider can confirm its identity by logging in with his credentials, namely username and password. The system allows also the spider to perform a Logout operation.

2. **Scrape Datas**: the spider can scrape periodically datas from the sites in order to update the system.

3. **Insert Hotel**: the spider has to insert the new hotels into the system if they are not present yet.

4. **Insert Review**: the spider has to insert the new reviews into the system if they are not present yet.

Note: the spider doesn't have to perform an insert for the nations and the cities because this information it's handled directly by the system.