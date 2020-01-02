
HotelMonitoring is an application that allows user to monitor the _hotellerie_ state whose data is taken from _social travel_ websites tripadvisor.com and booking.com.

When the application is launched, a list of all the commands available is immediately shown.

A "common" user can request to read the statistics or analytics of a nation or a city that can be specified. 

Statics and analytics refer to the rating of group of hotels, selected by nation or city, expressed by reviewers on TripAdvisor or Booking.

Specifically when asking for **statistics** the system will show **the number of hotels which specific rating of an attribute is included in 3 ranges: Positive, Medium and Negative**. 
The attributes considered in the statistics are:

*  Position
*  Cleanliness
*  Quality / Price
*  Service
*  Average Vote

When asking for **analytics** the system will show **the average rating vote from the reviews month by month of the current year and also a scoreboard from the most appreciated to the less one hotel attributes of the city or the nation selected**. 

At the end, the list of the hotels, with their attributes, from which statistics and analytics are made from is shown to the user.

If the user is an administrator, it can confirm its identity by logging in with its credentials. From this point the admin will be able to execute various operations not executable by common users such as:
* Delete an hotel: the admin may need to delete an hotel that is no longer in business
* Browse reviewers: the admin may want to delete from the database possible "troll users", not so uncommon to be found in site like Tripadvisor and Booking. With such goal in mind, the first thing to do is to read a list of all the reviewers 
* Find reviewer: the admin can search for a specific user, suspected to be a "troll". If the nickname is found in the database, all its reviews will be shown, and then the administrator can confirm or erase the suspect by conducting a personal analysis based on the votes and the texts of the reviews the reviewer has submitted.