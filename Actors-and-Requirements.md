## Main actors
The system provides a login interface to distinguish which actor is using the application. By default the user starting the application is considered a **Generic User**, then it can login as an **Administrator** or a **Spider**. 

**Generic user**: the generic user is interested in monitoring the state of the _hotellerie_ 
in one or more nations. The state of the hotellerie is described by statistics and analytics that the system provides on-demand to the user.

**Administrator:** the administrator is a user who can manage the entire application. He has the right to delete all the entities that appear in the system like hotels, reviews, reviewers, cities and nations. He also can change the login information of himself and of the spider.

**Spider:** the spider is a user who scrapes the informations stored by tripdadvisor.com and booking.com about the hotellerie and their reviewers from same nations and insert them in the application database. 


## Functional requirements
The system has to allow the users to carry out basic functions such as:

**(i)** to login

**(ii)** to read the command list

**(iii)** to read statistics about a city or a nation

**(IVi)** to read analytics about a city or a nation

**(Vi)** to delete an hotel or an user present in the DB

**(VIi)** to look for an hotel and, if it's present in the db, read the associated basic information and ratings

## Non Functional requirements

The system has to allow : 

**(i)** to the spider to insert new scraped data  into the mongoDB