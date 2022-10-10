The map is a react (+redux) app for displaying all companies on the fair and descriptions of them. The purpose is to make them easier to find for visitors. It is located in /map.

## Develop

How do I use the map for my year? The minimum required steps are:

1. Add the new information, such as logos and descriptions. This is done in [/map/src/store/reducers/companies.js](https://github.com/datasektionen/ddagen/blob/develop/map/src/store/reducers/companies.js). The file should have the following structure.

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

How is the data generated? I suggest, ask the Sales group for the excel file with all the data. Export it to a csv-file. Then write a python script that reads this file (easily done with a csv library), and output the relevant data with the above format.

Also, specify where the images are located, in the file [/map/src/components/CompanyDisplay/CompanyDisplay.js](https://github.com/datasektionen/ddagen/blob/develop/map/src/components/CompanyDisplay/CompanyDisplay.js)

During development, use `yarn build` in /map.

2. Now, the app must be build. This process is unfortunately not automated, and it could definitely be a project in the future to fix this.

To build, run `yarn build` in /map. Then, copy all the files in /map/build to /static/map. 

## History
* The map was originally written for D-Dagen 2019.
* D-Dagen 2022 it was resurrected, this time modified to handle two floors.
