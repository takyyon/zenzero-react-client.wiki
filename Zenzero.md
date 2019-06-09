# **Welcome to the Zenzero (AkA: The Ginger)**

## About

* Zenzero helps you in gaining knowledge about the food outlets in an area.
* Simply search a restaurant by any term (Afghani, Indian, American, Baked, Cake, etc) in a particular location and get the list of restaurants matching the search.
* You can also review any particular restaurant or view the reviews by fellow users by any restaurant.
* Zenzero also helps you in saving your favorite restaurant by marking it as a favorite.
* The owners regularly post certain events being organized by the restaurant.
* Users can view the events and mark themselves as interested to help the owners get an idea of the headcount.
* Users can also ask questions to the owners of any restaurants, by posting it on the community page.
* A user can view the profile of any other user, which will show his/her favorite restaurant and the events they are planning to go to. This profile page will also show the reviews made by this user.


## Data Source

* Yelp API: https://www.yelp.com/developers/documentation/v3
* Currently, we are planning to use the Yelp API to provide the list of restaurants.
* For the reviews/events, we will be using the local database which will also save the 2 different types of users.


## Tech Stack

* Client Side: ReactJS
* Server Side: NodeJS
* Database: MongoDB


## Links

* Client
    1. https://github.com/takyyon/zenzero-react-client
    2. https://zenzero-react-client.herokuapp.com/

* Server
    1. https://github.com/takyyon/zenzero-nodejs-server
    2. https://zenzero-nodejs-server.herokuapp.com/


## Types of Users

* General User: This type of user can view the restaurants, review any restaurant, post questions or mark going to an event.
* Restaurant Owner: This type of user can answer the questions posted by the above user, create events and edit the owner-section in the restaurant description.

_Note: An user can be of both the types also, but at a time can only function as one of the two. Toggleable using the upper corner dropdown._

 