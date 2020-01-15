## Analysis Classes
![Analysis Classes Diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/UML_Analysis_Classes.png)

### Analysis Classes Diagram Description

The diagram of Analysis Classes is formed by 6 entities: _Nation,City,Hotel,Review,Reviewer and User_.

The **User** entity represents the two type of user (administrator and spider) which identity is required to be confirmed through an operation of login; for that reason it has the attributes:
* username
* password

The **Nation** entity represents the geographical nation in which the Hotels are located. Its attribute is **name**  that regards the name of the Nation stored in the database.

The **City** entity, represents the geographical city in which the Hotels are located. It has only one attribute, **name**, that represent the city name. This entity and the Nation entity have a one to many relationship ( Nation 1-1..N City ) because each city belongs to only one nation but each nation can have more than one city ( but at least one) .

The **Hotel** entity represents an hotel, whose data have been scraped and inserted by the spider. Consequentially its attribute are: 

* name 
* address
* description
* number of reviews 
* average rating 

The last two attributes are statical and not dinamical because the scraper has the ability to take only the most recent reviews. So the computation done on them would have missed a big part of the review history and all the other ratings( cleanliness, quality/price, position and service) that the sites personally compute and the scraper could takes.

The **Hotel** entity and the **City** entity have a one to many relationship (City 1 - 1..N Hotel), because each hotel is located in only one city, and each city must have at least one hotel to be mapped.

The **Review** entity represents a generic reviews written by a reviewer. His attributes are:

* text
* vote
* month
* year

There is a one to many relationship between the **Hotel** entity and the **Rewiew** entity ( Hotel 1-0..N Review ), because it's possible that an hotel doesn't have any review but at the same time to have more than one; on the other hand, a review is done only on an Hotel.

The last entity is the **Reviewer** entity, whose only characterising attribute is the 'name'.

The **Reviewer** entity has a one to many relationship with the entity **Review** (Reviewer 1 - 1..N Review), because each review is done by only one reviewer, while each reviewer have done 0 or an undefined number of review. 

## Data Model

The entities in the Analysis Classes diagram have been translated into a document-type database, using the JSON syntax in the examples below. 

The first one is the **User collection** whose attributes are the same of the entity, with the addition of an identifier.

**User Collection**

```
{
   _id: 1111 
   Username: admin
   Password: admin
}
``` 
The second one is the **Hotel Collection**. 

Other than containing the attributes present in its entity, other additional fields have been added inside because of the traduction of the relationships present. 

First, both the 'Nation' and 'City' entities have been translated as attributes inside the collection. 

Second, each 'Review' entity per hotel has been inserted as an embedded document inside an array of reviews (in this way one of the most commonly used use case is easily satisfiable, in fact with this solution when an hotel is searched, the application has an immediate access to its reviews). 

Integrated inside each  embedded 'Review' document there is also the 'Reviewer', an attribute represeting the traduction of the relationship between the review and the reviewer.


**Hotel Collection**

```
{
   _id: 2356
   Name: Hotel Parco Verde
   Description: "Bellissimo hotel immerso nel verde"
   NumberReview: 21
   AverageRating: 6.0
   ServiceRating: 8.0
   CleanlinessRating: 7.0
   PositionRating: 8.0
   Nation: "Italia"
   City: "Napoli"
   Reviews: [
		{
                        _id: 3245
			Reviewer:"GuidoGagl"
			Text: " Bella posizione, ma sporco"
   			Vote: 8.0
   			Month: 'dec'
   			Year: 2018
		},
		
		{	
                        _id: 3789
			Reviewer:"MatteoD"
			Text: " Mi sono trovato molto bene!"
   			Vote: 9.0
   			Month: 'nov'
   			Year: 2018
		}
	     ]
}
```

