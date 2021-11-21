**NOTE:** This is a very ad hoc project with many weird and wonky solutions. Take it for what it is and don't hesitate to modify any code in it. 

# Description
The primary use case of the clicker is to count the number of visitors at attending d-dagen. The clicker app is located under [ddagen/clicker](https://github.com/datasektionen/ddagen/tree/develop/clicker) in the root folder and can be accessed via [ddagen.se/clicker](https://ddagen.se/clicker). The app consists of two components. The front-end, located in this repo, and a web server. 

## Front end
The job of the front-end is to display and update the count. When the increase or decrease button is pressed a HTTPS PUT request is sent to the server to increase or decrease the count. It then fetches the new value from the server and displays it. The front-end is written in react and is pretty simple so it shouldn't be an issue if you haven't used react previously. When you've done your changes to the app you need to update the version on the ddagen.se/clicker. To do this run `./build.sh` (run `chmod 744 build.sh` if it you get `premission denied`). The reason one needs to run the build script is that [`app.py`](https://github.com/datasektionen/ddagen/tree/develop/app.py) redirects to [`static/clicker`](https://github.com/datasektionen/ddagen/tree/develop/static/clicker) and not to [`clicker`](https://github.com/datasektionen/ddagen/tree/develop/clicker). It is surely possible to make `app.py` return the files in `clicker`, but I couldn't be bothered to figure it out since the current solution works fine.

## Documentation of UI
[[images/clicker-annotated.png | image of site annotated]]

1. This is where the count shows up. It's updated automatically when `count` is updated in [`Clicker.tsx`](https://github.com/datasektionen/ddagen//blob/develop/clicker/src/component/Clicker.tsx). 
2. Is the settings icon that toggles weather to show items 3-6.
3. Is not implemented yet but is supposed to be a manual fetch of the data. Mostly for debugging.
4. Is a text-field where input for 5 and 6.
5. Is a way to manually set the count to a desired value. Not implemented yet.
6. Is not implemented but supposed to set the IP or URL of the server to connect to. Currently the IP is set at the top of [Communication.ts](https://github.com/datasektionen/ddagen/blob/develop/clicker/src/scripts/Communication.ts).
7. Increases the count by one by sending a PUT request to the server.
8. Same as above but decreases.

## Web server
In short, when using this during d-dagen 2021 I set up a Spring server that hosted the server at home that all the clients connected to. However, this was, and still is, a bad solution on many levels. A more ideal setup would be that the clicker is hosted on one of Datasektionens servers, but due to time constraints and some other factors this wasn't really an option. So to make this work there are two solutions, 1. Host it on your own local machine (definitely not recommended) or 2. host it on Datasektionens. If you decide to host it on your own you can either contact me at (psoderlu@kth.se)[mailto:psoderlu@kth.se] for more info or create your own server. If you're smart you talk do (Systemansvarig)[mailto:d-sys@d.kth.se] and ask him/her for help on how to host it. This route would mean you have to figure out how to build the server again.

# TO-DO:
The long term goal for the clicker app is to develop it to the point where it can be used by multiple groups simultaneously and make it it's own system that everyone in Datasektionen can use. Short term the things that needs to be done is set up a real server for the API and implement the ability to set a custom count and IP.