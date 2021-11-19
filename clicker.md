# Clicker
**NOTE:** This is a very ad hoc project with many weird and wonky solutions. Take it for what it is and don't hesitate to modify any code in it. 

The clicker app is located under [clicker](https://github.com/datasektionen/ddagen/tree/develop/clicker) in the root folder and can be accessed via [ddagen.se/clicker](https://ddagen.se/clicker).

The app consists of two components. The front-end, located in this repo, and a web server, more on that later. 

## Front end
The job of the front-end is to display and update the count. It does this by sending HTTPS requests to the web server. 

The front-end is written in react put is pretty simple so it shouldn't be an issue if you haven't used react previously. 

When you've done your changes to the app you need to update the version on the ddagen.se/clicker. To do this 
To update the version on the site run `./build.sh` (run `chmod 744 build.sh` if it you get `premission denied`).

## Web server


The clicker works by sending HTTP requests to a server where the API for the clicker is hosted.