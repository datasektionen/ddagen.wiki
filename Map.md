The map is a react (+redux) app for displaying all companies on the fair and descriptions of them. The purpose is to make them easier to find for visitors. It is located in /map.

## Develop

How do I use the map for my year? The minimum required steps are the following.

Add the new information, such as logos and descriptions. This is done in [/map/src/store/reducers/companies.js](https://github.com/datasektionen/ddagen/blob/develop/map/src/store/reducers/companies.js). The file should have the following structure:

```
const companies = [
  {
    "name": "SAAB",
    "description": "Airplanes and stuff",
    "img": {
      "default": "saab.png",
      "placeholder": "saab.png"},
    "position": 15,
    "website": "https://saab.se/"
  },
  ...
];
export default companies;
```

How is the data generated? I suggest, ask the Sales group for the excel file with all the data. Export it to a csv-file. Then write a python script that reads this file (easily done with a csv library), and output the relevant data with the above format. Also, specify where the images are located, in the file [/map/src/components/CompanyDisplay/CompanyDisplay.js](https://github.com/datasektionen/ddagen/blob/develop/map/src/components/CompanyDisplay/CompanyDisplay.js).

Now, a new map has to be uploaded in [https://github.com/datasektionen/ddagen/tree/develop/map/src/assets](/map/src/assets) This is an svg-file which contains all the ID's, so that they can be connected to the corresponding "position" in companies.js. Have a look at the source code for last year's svg, and I suggest to start from that one when making a new map. If you want to use an open source program for this, Inkscape can be used.

During development, use `yarn start` in /map. Changes you make will automatically be visible.

When you're done, the app must be built. This process is unfortunately not automated, and it could definitely be a project in the future to fix this. To build, run `yarn build` in /map. Then, copy all the files in /map/build to /static/map. To test the build, go to the root folder and run `flask start`, and go to localhost/map in your browser.

## History
* The map was originally written for D-Dagen 2019.
* D-Dagen 2022 it was resurrected, this time modified to handle two floors.
