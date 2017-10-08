# Smooth Proposal

## Background & Overview

The Smooth app is designed to provide an optimized path of travel in San Francisco. When plotting a route, users will be able to rank their priorities for the journey to choose a safe, efficient path with low changes in elevation.

When planning a trip with a service such as Google Maps, pedestrians and bikers may unwittingly travel across steep hills or through unsafe neighborhoods. By assigning a safety score to each intersection and calculating the change in altitude over each road, Smooth is designed to avoid undesirable areas and make travel more safe and pleasant for its users.

## Functionality & Minimum Viable Product

At minimum, the app will satisfy the following criteria with adequate styling and smooth, bug-free navigation:

- [ ] Ability to map optimized route based on safety
- [ ] Ability to map optimized route based on changes in elevation
- [ ] Option to set route preferences
- [ ] Users given the ability to open a third-party transportation service
- [ ] Demo website showcasing relevant app features
- [ ] Production README

### Bonus Features

- [ ] Incorporate option for scenic travel
- [ ] Custom live travel view instead of opening Google Maps
- [ ] Add data from crime statistics to avoid specific areas based on time of day
- [ ] Addition of Node backend for user authentication and server-side script processing

## Wireframe

The app will provide the following custom views:

* **Loading Screen:** The loading screen will be displayed as the app loads.
* **Home Screen:** From the home screen, users can toggle a menu, enter an address, or select route preferences.
* **Menu:** On the menu, users can set their default route options, get help using the app, or call for a ride using Uber or Lyft.
* **Route Options:** From the route options component, users move sliders to weight their preferences for their route. They can also save the current configuration as a default for future trips.
* **Select Route:** This screen is displayed when users choose to enter an address from the home screen. They can choose from a recent destination, enter a new address, or search local places, such as gas stations or restaurants.
* **Route:** Once users have chosen their destination, they will be given an overview of their route, with time to destination and a custom message. From here, they can click on 'start' to be taken to Google Maps for live routing. They can click on the link in the custom message to get a ride. They can also toggle a heat map of crime along their route.
* **Crime Heat Map (Bonus Feature):** Utilizing our precompiled crime data, users can view a heat map of criminal activity along their route.

### Loading Screen

![Loading Screen](./images/loading_screen.png)

### Home Screen

![Home Screen](./images/home_screen.png)

### Menu

![Menu](./images/menu.png)

### Route Options

![Route Options](./images/route_options.png)

### Select Route

![Select Route](./images/select_route.png)

### Route

![Route](./images/route.png)

### Crime Heat Map (Bonus)

![Crime Heat Map](./images/heat_map.png)

## Technologies & Technical Challenges

This application will be built with the MERN stack, utilizing precompiled data to determine an optimized route. The following is a summary of the technologies used in the app, along with their specific uses in our application:

* [MongoDB](https://www.mongodb.com/)/[Express](https://expressjs.com/): The Mongo database will be used in our app to store data for each node and path. It allows us to store our data as JSON objects, and provides a simple interface for connecting our database with the run-time environment. Express sets the routes for data retrieval and is designed specifically to work with Node.js.

* [Node](https://nodejs.org/en/): Node is a lightweight run-time environment which allows us to run JavaScript on the server.

* [React Native](https://facebook.github.io/react-native/): This framework allows developers to build mobile apps using only JavaScript. This is perfect for Smooth, since the use case for our app is primarily on mobile. It also allows us to prototype quickly and iterate on our designs, with live updates on each of our teams' mobile devices.

* [Road Network API](https://github.com/djfletcher/RoadNetworkAPI): Daniel Fletcher's Road Network API contains data that treats every intersection within San Francisco as a node, with paths between them represented as lines with the corresponding node IDs. Our team will add the additional data points of elevation change and a safety rating to each path. The app will determine user preferences to weight the relative importance of safety and a flat route. Utilizing a variation of Dijkstra's single-source, shortest path algorithm, an optimum route will be determined and return a set of waypoints along its path.

* [Google Maps API](https://developers.google.com/maps/): The Google Maps API was used to retrieve altitude data for each node based on latitude and longitude. We will also make a request to this API for each requested route, passing it the set of waypoints returned by our algorithm. This returns an ordered set of points along the route, which will be used to draw the route on our map with polylines.

### Specific Challenges:

* Extrapolating crime data to the paths in a useful and meaningful way
* Setting parameters for the algorithm which return a realistic path and limited number of waypoints
* Drawing a path on our map using points returned from the Google Maps API

## Weekend Accomplishments

**Saturday:** Our group will determine the algorithm we will use to find the optimum route. We will decide how to relatively weight user preferences, and discuss practical application of the algorithm based on the data we have available. We will determine our method for ranking safety and elevation at each node and add that information to our dataset. Ideally, we will implement a basic version of our algorithm with visual cues so that we can see it an action.

**Sunday:** Our group will create a wireframe for our app with a sleek UI. We will setup the Rails backend and begin constructing our MVCs. We plan to do research on React Native, and choose the best method for using it with Google Maps. By the end of the day, we will have determined our milestones and delegated responsibility for each one. We will finish writing our proposal and submit it for review.

## Group Members and Work Breakdown

## Implementation Timeline