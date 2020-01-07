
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

In addition, the user can search a specific reviewer or hotel and if it's found by the application in the db, their relative informations (namely,for an hotel the nation,city,number or reviews and all the ratings, while for an user all of the reviews it has done) will be shown.


If the user is an administrator, it can confirm its identity by logging in with its credentials. 
From this point the admin will be able to execute various operations not executable by common users such as:

* Delete a nation: the admin may not be interested in monitoring a specific nation, and its city, anymore

* Delete a city: the admin may not be interested in monitoring a specific city, with its hotel, anymore

* Delete an hotel: the admin may need to delete an hotel that is no longer in business

* Delete a reviewer: This operation should be, ideally, preceded by the find of a specific reviewer, so that all of its reviews can be read. In the case, after analyzing the content of the text and the vote of such reviews, the user is detected as a "troll", not so uncommon to be found in site like Tripadvisor and Booking, the admin can delete the reviewer from the db, reviews included.

- Delete a review: There is the case where not all the reviews a reviewer has done all are all false. In that case is preferable to delete only the specious ones.

- Find user: the admin can search for an admin or the scraper. If it's found, its information (such as the password) will be shown and can be later on modified

If the user is a spider, it can login with its credentials.
From this point the spider will be able to execute some functions not available to the common user such as:

* Scrape datas: the spider can scrape some data, saving them in a specific file that can be next accessed to insert
the relative informations in the db

* Insert hotel: the spider can insert an hotel in the db with all of its information

* Inser review: the spider may just need to add a single review to an hotel, if the hotel is yet present in the db 