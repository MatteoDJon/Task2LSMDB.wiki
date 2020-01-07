## Analysis Classes
![Analysis Classes Diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/UML_Analysis_Classes.png)

Qui la descrizione del diagramma delle classi d'analisi

## Data Model

Qui la descrizione di come abbiamo implementato il diagramma delle classi d'analisi usando JSON e MongoDB
( come abbiamo esplicitato le relazioni ? City e Nation come attributi, Review attraverso document embedding, Reviewer come attributo di Review )
--> due sole collection: Hotel e User



The entities represented in the UML Analysis Classes has been translated into the database with 4 collections. <br/>The polar star for these realization is the intention of translating the entities into a data structure that can be best suited for our use cases.

The first collection is the _nation_ collection. <br/>
This specific collection is usefull for when the application needs to retrieve a list of all the nations mapped in the db ( an operation executed everytime the generic user requests to read the statistics or analytics and must decide on which ). Inside the collection it has also been decided to embed the cities; in this way when a nation has been selected, it's not necessary to access again on the db to read the cities. Each city embedded contains also a list of all the hotel located on it; with these solution once a city has been selected, the application yet knows on which hotels compute the statistics or analytics.

The attributes will then be the following:

- MongoID
- Name
- Cities

The second collection is the _hotel_ collection. <br/> This collection contains all the informations related to an hotel namely the name, description,number of reviews and all the ratings, each one corresponding to a characteristic evaluated in the sites. All the ratings are statically inserted because are all personally evaluated in TripAdvisor and Booking and the application won't have the necessary information to compute them; the only exception could have been the 'numberReview' and 'averageReview' that could have been obtained with the reviews in the db, but if that solution is adopted a lot of the "history" of the reviews would have been lost because in our db only the most recent reviews are present.  Given that it's also on our use cases to, once there is a search for an hotel, read all the reviews related to it, all the reviews have been embedded inside. In addition, each review is indexed by the application before being inserted so that it can be individually identified.


The attributes will then be the following:

- MongoID 
- Name
- Description
- NumberReview
- AverageRating
- ServiceRating
- CleanlinessRating
- PositionRating
- Nation
- City
- Reviews

The third collection is the _reviewer_ collection. <br/> This collection contains the name of the reviewer and also a list of all the ID of the review it has done. An alternative solution could have been to embed into this collection its reviews; but that would have been a redundancy given they are yet present in the 'hotel' collection, and it's not justified by the fact that the operation of searching for a reviewer and consequentially read its reviews is executed way fewer time than the research of an hotel ( and therefore it's not a problem to access again to the db to read the reviews from the 'hotel' collections).

The attributes will then be the following:

- MongoID
- Name
- Reviews

The last collection is the _user_ collection. <br/> This collection contains the username, the password . This collection will contain only two document, one for the admin and one for the scraper, and it's necessary to allow them to login and have the possibility to execute the specific operations described in the use cases.

The attributes will then be the following:

- MongoID
- Username
- Password
- Privilege

## Data Implementations:Collection

The data implementation has been done using the JSON format

**Nation Collection**


```
{
   _id: 2333
   Name: Italia
   Cities: [
		{
			cityName:"Napoli"
                        hotelList: [ 123,456 ]
		},
		
		{	
			cityName:"Genova"
			hotelList: [ 321,421 ]
		}
	     ]
}
```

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

**Reviewer Collection**

```
{
   _id: 2356
   Name: GuidoGagl
   Reviews:[ 3245, 6781 ]
}

```

**User Collection**

```
{
   _id: 1111 
   Username: admin
   Password: admin
}

``` 
