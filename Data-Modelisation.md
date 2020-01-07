## Analysis Classes
![Analysis Classes Diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/UML_Analysis_Classes.png)

## Analysis Classes Diagram Description

The diagram of Analysis Classes is formed by 6 entities: Nation,City,Hotel,Review,Reviewer and User.

The _User_ entity represents the two type of user (administrator and spider) which identity is required to be confirmed through an operation of login; for that reason it has the attributes username and password.

The _Nation_ entity and the _City_, entity, both with the attribute 'name', represent respectively a nation and a city that will be mapped in the db. They have a 1-1..N relationship because each city belongs to only one nation but each nation can have more than one city(but at least one, otherwhise is useless to have a nation without a city).

The _Hotel_ entity represents an hotel, whose data have been scraped and inserted by the spider. Consequentially its attribute are the name,the address,the description, the number of reviews and the average rating ( this two attributes are statical and not dinamical because it has been decided to insert only the most recent reviews and so, the computation done on them would have missed a big part of the review history) and all the other ratings( cleanliness, quality/price, position and service) that the sites personally compute. 
The _Hotel_ entity has a 1..N-1 relationship with the _City_ entity, because each hotel is located in only one city, and each city must have at least one hotel to be mapped.
The _Hotel_ entity also have a 0..N-1 relationship with the _Review_ entity, because it's possible that an hotel doesn't have any review but at the same time to have more than one; on the other hand, a review is done only on an Hotel.

The _Review_ entity represents a generic reviews written by a reviewer. For that reason, there is a 1-0..N with the _Reviewer_ entity, because each review is done by only one reviewer, while each reviewer can have done 0 or an undefined number of review. The attributes are the text,vote, month and year.

The last entity is the _Reviewer_ entity, whose only characterazing attribute is the 'name'.

## Data Model

The entities in the Analysis Classes diagram have been translated into the database using JSON and MongoDB with two collections.

The first one is the _User_ collection whose attributes are the same of the entity, with the addition of the MongoID.

**User Collection**

```
{
   _id: 1111 
   Username: admin
   Password: admin
}

``` 
The second one is the _Hotel_ Collection. Other than containing the attributes present in its entity, other additional fields have been added inside because of the traduction of the relationships present.
First, both the 'Nation' and 'City' entities have been translated as attributes inside the collection. 
Second, each 'Review' entity per hotel has been inserted as an embedded document inside (in this way one of the most commonly used use case is easily satisfiable, in fact with this solution when an hotel is searched, the application has an
immediat access to its reviews). Integrated inside each  embedded 'Review' document there is also the 'Reviewer', an attribute represeting the traduction of the relationship between the review and the reviewer.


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

