**NOTE:** This is a very ad hoc project with many weird and wonky solutions. Take it for what it is and don't hesitate to modify any code in it. 

# Description
The primary use case of the clicker is to count the number of visitors at attending d-dagen. The clicker app is located under [ddagen/clicker](https://github.com/datasektionen/ddagen/tree/develop/clicker) in the root folder and can be accessed via [ddagen.se/clicker](https://ddagen.se/clicker). The app consists of two components. The front-end, located in this repo, and a web server. 

## Front end
The job of the front-end is to display and update the count. When the increase or decrease button is pressed a HTTPS PUT request is sent to the server to increase or decrease the count. It then fetches the new value from the server and displays it. The front-end is written in react and is pretty simple so it shouldn't be an issue if you haven't used react previously. 

Currently if you press the gear icon four items will show up, none of which is implemented yet. The thought of the first one is to manually fetch the current count from the server. I doubt this will ever be needed in practice but it doesn't hurt to have. The second is a input field

When you've done your changes to the app you need to update the version on the ddagen.se/clicker. To do this 
To update the version on the site run `./build.sh` (run `chmod 744 build.sh` if it you get `premission denied`).

## Web server

# TO-DO:
