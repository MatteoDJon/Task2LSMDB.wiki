## Data Model
![Analysis Classes Diagram](https://github.com/MatteoDJon/Task2LSMDB/blob/master/img/UML_Analysis_Classes.png)

The main entities, realized in the database, represent the classes depicted in the UML Analysis Classes.

**Nation** 

The 'nation' entity has all the statistics, each one expressed through an attribute, the user is interested in.
In the project it is prefered to use, even if the attributes regarding the statistics can be computed run-time, static fields for optimisation reason, because we imagine that such fields will be update once in a while, when the scraper is executed with the goal of getting the new data to insert.
The attributes are the following:

- MongoID
- Name
- positionStatistics
- serviceStatistics
- qualityPriceStatistics
- cleanlinessStatistics
- averageStatistics

**City**

The 'city' entity, for the same reasons of the 'nation' entity, has as many static fields as the number of statistics the user is interested in reading.
The attribute are the following:

- MongoID
- Name
- qualityPriceStastics
- averageStatistics
- cleanlinessStatistics
- serviceStatistics
- positionStatistics

**Hotel**

The 'hotel' entity is the main entity of the application, which informations have been completly scraped from tripadvisor or booking. The data obtained have been, for each hotel, normalized ( for example, the ratings in tripadvisor vary from 0 to 5, while on booking from 0 to 10) and when needed, filled with predetermined values in the case of missing fields.
In this case the data are strictly related to what it is insered in the db and no further computation is needed to be done.
The attributes are the following:

- MongoID
- Name
- Description 
- averageRating
- numberReview
- serviceRating
- cleanlinessRating
- positionRating

In the application, an update of one of the ratings or the delete of an hotel will be managed, other than the needed operation on the db, with a consequential variation of the relative statistics on the city, and on cascade on the nation ( because as explained before both these entities possess only static fields).

**Review**

The 'review' hotel has the informations about a judgment done by a reviewer on an hotel.
The attributes are the following:

- MongoID
- Text
- Vote
- Month
- Year

**Reviewer**

The 'review' hotel contains the scraped information relative to a reviewer.
The attributes are the following:

- MongoID
- userName
- numMediumReview
- numTerribleReview
- numPoorReview 
- numGoodReview
- numExcellentReview

All the num-X-Review are static fields because only one of the values will be updated only when a review is manually deleted from an administrator, and for that reason a run-time computation is not needed.

## Data Implementations: Collections 

The data implementation has been done using the JSON format for all the collections.

**Nation Collection**

```

{
   _id: 1234
   Name: Italia
   positionStatistics: [ 5,4,7 ]
   serviceStatistics: [ 3,5,8 ]
   qualityPriceStatistics: [ 1,14,1 ]
   cleanlinessStatistics: [ 2,2,10 ]
   averageStatistics: [ 5,6,5 ]
}

```

As it can be noticed, all the statistics fields are vectors of three values. Each of the value represent the number of hotels included into a specific range of valutation ( for istances, the first value of an array corresponds to the number of hotel whose attribute rating is >=7, the second value to the the number of attribute rating between 7 and 4, and the third to the remaining).
 
**City Collection**

```

{
   _id: 3456
   NationID: 1234
   Name: Cagliari
   qualityPriceStastics: [ 1,2,3 ]
   averageStatistics: [ 3,2,1 ]
   cleanlinessStatistics: [ 2,1,3 ]
   serviceStatistics: [ 1,1,4 ]
   positionStatistics: [ 0,1,5 ]
   hotelList: [ 2356,5678,7893,...,4356 ]
}

```

For the same reason of the 'nation' collection the statistics fields are vector formed by three number( number of hotel with an "excellent" valutation, "average" valutation and "poor" valutation).
The 1-N relationship between the 'city' and the 'hotel' has been implemented on the hotel side with the 'document references' model, so the hotelList is a field containing all the MongoID of the hotels present in the city.

**Hotel Collection**

```

{
   _id: 2356
   Name: Hotel Parco Verde
   Description: "Bellissimo hotel immerso nel verde"
   numberReview: 21
   averageRating: 6.0
   serviceRating: 8.0
   cleanlinessRating: 7.0
   positionRating: 8.0
   cityID: 3456
   reviewList: [ 456,237,...,675 ]
}

```

In the hotel collection there aren't any vector field because each rating has a single value, the one scraped from tripadvisor or booking. 
The relation 1-N with the 'city' is implemented on the 'hotel' colleciton with the cityID, a field containing the MongoID of the city where the hotel is situated.
On the other hand, the 1-N relationship between the 'hotel' and the 'reviews  has still been implemented with the 'document references' model, implying that on the hotel side it is present a field "reviewList" containing all the MongoID of the reviews related to the hotel.

**Review Collection**

```

{
   _id: 456
   Text: " Bella posizione, ma sporco"
   Vote: 8.0
   Month: dec
   Year: 2018
   ReviewerID: 4532
}

```

The relationship 1-N between the 'hotel' and the 'review' has been implemented on the review side without any field. The reason behing the choice is the unidirectionality of the relationship: given that the 'vote' field or any other one present in the collection has no influence on any value in the 'hotel' collection, there isn't any interest in going back to the hotel on which the review is done.
On the contrary, it has been decided to add the 'ReviwerID' to the 'review' collection so that, in the case the administrator is deleting one of the reviews, it can easily going back to the reviewer and then change, if needed, one of the num-X-Review.

**Reviewer Collection**

```

{
   _id: 4532
   userName: GuidoGagl
   numMediumReview: 3
   numTerribleReview: 2
   numPoorReview: 4  
   numGoodReview: 3
   numExcellentReview:1
   ReviewList: [ 456,321 ]
}

```

The relationship 1-N with the 'review' has been implemented, always using the 'document references' model, with the field "ReviewList", containing all the MongoID of the reviews done by the reviewer. 
