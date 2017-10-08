# Smooth Proposal

## Background & Overview

The Smooth app is designed to provide an optimized path of travel in San Francisco. When plotting a route, users will be able to rank their priorities for the journey to choose a safe, efficient path with low changes in elevation. The app will collect user input and optimize future routes by incorporating the new data.

## Functionality & Minimum Viable Product

* Users will be able to choose a walking or biking route that avoids steep hills. The app will use altitude data from the OpenStreetMaps API to determine routes which meet this criteria.

* Roads will have a safety ranking based on crime statistics from the city of San Francisco. This will allow users to plot routes which avoid unsafe areas of the city.

* Daniel Fletcher's Road Network API contains data that treats every intersection within San Francisco as a node, with paths between them represented as lines with the corresponding node IDs. Our team will add the additional data points of elevation and a safety rating to each path. The app will determine user preferences to weight the relative importance of safety and a flat route. Utilizing a variation of Dijkstra's single-source, shortest path algorithm, an optimum route will be determined and mapped to Google Maps.

### Bonus Features

* Incorporate time data from crime statistics to avoid certain areas in day/night.
* Users given the option to choose routes which take them past significant landmarks or points of interest.

## Wireframe

![Loading Screen](./images/loading_screen.png)
![Home Screen](./images/home_screen.png)
![Menu](./images/menu.png)
![Route Options](./images/route_options.png)
![Loading Screen](./images/loading_screen.png)
![Select Route](./images/select_route.png)
![Route Overview](./images/route_overview.png)
![Route](./images/route.png)
![Crime Heat Map](./images/heat_map.png)

## Technologies & Technical Challenges

* [OpenStreetMaps API](http://wiki.openstreetmap.org/wiki/API)
* [Google Maps API](https://developers.google.com/maps/)
* [Road Network API](https://github.com/djfletcher/RoadNetworkAPI)
* [React Native](https://facebook.github.io/react-native/)

## Weekend Accomplishments

**Saturday:** Our group will determine the algorithm we will use to find the optimum route. We will decide how to relatively weight user preferences, and discuss practical application of the algorithm based on the data we have available. We will determine our method for ranking safety and elevation at each node and add that information to our dataset. Ideally, we will implement a basic version of our algorithm with visual cues so that we can see it an action.

**Sunday:** Our group will create a wireframe for our app with a sleek UI. We will setup the Rails backend and begin constructing our MVCs. We plan to do research on React Native, and choose the best method for using it with Google Maps. By the end of the day, we will have determined our milestones and delegated responsibility for each one. We will finish writing our proposal and submit it for review.

## Implementation Timeline