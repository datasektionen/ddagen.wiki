**NOTE:** This is a very ad hoc project with many weird and wonky solutions. Take it for what it is and don't hesitate to modify any code in it. 

# Description
The primary use case of the clicker is to count the number of visitors at attending d-dagen. The clicker app is located under [ddagen/clicker](https://github.com/datasektionen/ddagen/tree/develop/clicker) in the root folder and can be accessed via [ddagen.se/clicker](https://ddagen.se/clicker). The app consists of two components. The front-end, located in this repo, and a web server. 

## Front end
The job of the front-end is to display and update the count. When the increase or decrease button is pressed a HTTPS PUT request is sent to the server to increase or decrease the count. It then fetches the new value from the server and displays it. The front-end is written in react and is pretty simple so it shouldn't be an issue if you haven't used react previously. When you've done your changes to the app you need to update the version on the ddagen.se/clicker. To do this run `./build.sh` (run `chmod 744 build.sh` if it you get `premission denied`). The reason one needs to run the build script is that [`app.py`](https://github.com/datasektionen/ddagen/tree/develop/app.py) redirects to [`static/clicker`](https://github.com/datasektionen/ddagen/tree/develop/static/clicker) and not to [`clicker`](https://github.com/datasektionen/ddagen/tree/develop/clicker). It is surely possible to make `app.py` return the files in `clicker`, but I couldn't be bothered to figure it out since the current solution works fine.

## Documentation of UI
![image of site annotated](https://github.com/datasektionen/ddagen/blob/develop/clicker/images/clicker-annotated.png)

1. This is where the count shows up. It's updated automatically when `count` is updated in [`Clicker.tsx`](https://github.com/datasektionen/ddagen//blob/develop/clicker/src/component/Clicker.tsx). 
2. Is the settings icon that toggles weather to show items 3-6.
3. Is not implemented yet but is supposed to be a manual fetch of the data. Mostly for debugging.
4. Is a text-field where input for 5 and 6.
5. Is a way to manually set the count to a desired value. Not implemented yet.
6. Is not implemented but supposed to set the IP or URL of the server to connect to. Currently the IP is set at the top of [Communication.ts](https://github.com/datasektionen/ddagen/blob/develop/clicker/src/scripts/Communication.ts).
7. Increases the count by one by sending a PUT request to the server.
8. Same as above but decreases.

## Web server

# TO-DO:
