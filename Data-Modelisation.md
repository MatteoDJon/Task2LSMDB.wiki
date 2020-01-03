## Data Model
![Analysis Classes Diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/UML_Analysis_Classes.png)

The entities represented in the UML Analysis Classes has been translated into the database with a single collection, the *hotel* collection. The reason for that choice is that:
- both the 'nation' and 'city' entity has only one attribute,the "name". It's useless to create two set of documents having only that single field, therefore it has been decided to integrate both of them inside the 'hotel' collection

- the reviewer, for the same reason of 'nation' and 'city' (the single field) has been integrate inside the'review'
- the 'review' document could be theoretically a collection, linked with a bidirectional relationship, realized with the 'document linking' paradigm, together with the 'hotel'. But for what are our use cases (in particular, for the one that when we search for an hotel, if it's present its reviews will be shown) it is preferable to adopt the 'document embedding' solution, aggregating the review inside the 'hotel collection'. In this way the appliction won't have the need to read the in the mongodb for a specific 'hotel' and then access again to the db for each 'reviewID' present in the list of the reviews of the hotel.

The attributes in the 'hotel' will then be the following

- MongoID
- Name
 -Description
- averageRating
- numberReview
- cleanlinessRating
- serviceRating
- positionRating
- qualityPriceRating
- Nation
- City
- Reviews

## Data Implementations:Collection

The data implementation has been done using the JSON format

**Nation Collection**

Caso d'uso:

- collection nation per quando voglio sapere tutte le nazioni->quindi il nome
- cities: campo cityName per quando dalla nazione,voglio conoscere tutte le città che ci sono;
          campo cityID per quando scelgo una città,posso direttamente accedere al suo document

```
{
   id: 2333
   Name: Italia
   Cities: [
		{
			cityName:"Napoli"
                        cityID:123
		},
		
		{	
			cityName:"Genova"
			cityID:456
		}
	     ]
}
```
 
**City Collection**

Hotels: - campo hotelName per quando una volta scelta la città,voglio far vedere i nomi
        - campo hotelLink per accedere ai document degli hotel su cui fare le statistiche

```
{
   id: 123
   Name: Napoli
   Hotels: [
		{
			hotelName:"Napoli"
                        hotelID:123
		},
		
		{	
			hotelName:"Genova"
			hotelID:456
		}
	     ]
}
```

**Hotel Collection**

- campo reviews: embedded dentro hotel collection perchè così evitiamo di nuovo di accedere a mongo (come si farebbe con 
                document linking) nel caso d'uso in cui voglio cercare un hotel con la find

```
{
   id: 2356
   Name: Hotel Parco Verde
   Description: "Bellissimo hotel immerso nel verde"
   numberReview: 21
   averageRating: 6.0
   serviceRating: 8.0
   cleanlinessRating: 7.0
   positionRating: 8.0
   nation:"Italia"
   city: "Napoli"
   reviews: [
		{
			reviewer:"GuidoGagl"
			Text: " Bella posizione, ma sporco"
   			Vote: 8.0
   			Month: 'dec'
   			Year: 2018
		},
		
		{	
			reviewer:"MatteoD"
			Text: " Mi sono trovato molto bene!"
   			Vote: 9.0
   			Month: 'nov'
   			Year: 2018
		}
	     ]
}
```

**Reviewer Collection**

campo reviews con - tutti i dati delle reviews per quando cerco un reviewer e ne leggo tutte le reviews anche(embedded per 
                   evitare di accedere due volte)
                  - con hotelID dentro che può essere utile quando faccio la delete del reviewer per levare le review 
                    associate al reviewer anche dal hotel document relativo



```
{
   id: 2356
   Name: GuidoGagl
   reviews: [
		{
                        HotelName: Hotel Parco Verde
                        HotelID: 2356
			Text: " Bella posizione, ma sporco"
   			Vote: 8.0
   			Month: 'dec'
   			Year: 2018
                        
		},
		
		{	
			HotelName: Hotel Gergogli
                        HotelID:2343
			Text: " Così così"
   			Vote: 7.0
   			Month: 'set'
   			Year: 2018
		}
	     ]
}
```

