## Main actors
The system provides a login interface to distinguish which actor is using the application. By default the user starting the application is considered a **Generic User**, then it can login as an **Administrator** or a **Spider**. 

**Generic user**: the generic user is interested in monitoring the state of the _hotellerie_ 
in one or more nations. The state of the hotellerie is described by statistics and analytics that the system provides on-demand to the user.

**Administrator:** the administrator is a user who can manage the entire application. He has the right to delete all the entities that appear in the system like hotels, reviews, reviewers, cities and nations. He also can change the login information of himself and of the spider.

**Spider:** the spider is a user who scrapes the informations stored by tripdadvisor.com and booking.com about the hotellerie and their reviewers from same nations and insert them in the application database. 

## Functional requirements
### Functional user requirements
Following the functional requirements divided by user

#### Generic User
* to read the command list
* to read statistics about a city or a nation
* to read analytics about a city or a nation
* to search for an hotel and, if it's present in the system, to read the associated basic information, such as nation, city, address, description and ratings and to read all the reviews done for this hotel. 
to search for a reviewer and, if it's present in the system, to read its reviews.

#### Administrator User
* to login
* to perform the same operation that a **Common User** can does.
* to delete an hotel
* to delete a review
* to delete a reviewer and all of its reviews associated
* to delete a city and all of its hotel associated
* to delete a nation and all of its hotel and city associated 

#### Spider User
* to scrape the interesting datas from tripadvisor.com and booking.com
* to login
* to insert the new scraped data in the system

### Functional System requirements
* to calculate the statistics for a desired city or nation.
* to calculate the analytics for a desired city or nation. 

## Non Functional requirements
* Capability of handling large volume of datas, since that the scraper will takes continuously datas from 2 big websites.
* Capability of handling datas that would change in time: since that, both tripadvisor and booking, can update the style of their site whenever they want it is important that the application can handle datas that can change in terms of type and concept. 
* High availability of the datas in order to allow the user to use the application every moment it wants.
* Good disaster recovery system, since that it is too difficult for the scraper takes datas from the sites that are made a lot of time ago ( due to tripadvisor and booking policy ). So if there is a datas loss, it is impossible to recovery all the datas with the scraper.
* Low response time when asking for analytics or statistics to make the application more interactive.
* A certain level-of consistency of the datas stored in order to show to users usually the newer datas.