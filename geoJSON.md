# geoJSON 
***
  files of COD administrative boundaries have been created for Mozambique to level 3. There is the means to export these from the server in geoJSON format, however, geometries are sometimes too complex for this purpose, so the files pre-processed in a methodical manner are made available on Amazon S3. Several clients may make use and display the geoJSON in a meaningful way. To check these out and use them in your ArcMAP application, you need the Data Interoperability extension. 
1. Open ArcMAP/ArcGIS Desktop
2. Open/activate the ArcCatalog window
3. Locate the "Add Interoperability Connection" from the Interoperability Connections sources
4. Double click to show the dialog with options to browse to the url of the geoJSON
![geoJSON folder](https://github.com/UGA-ITOSHumanitarianGIS/mapservicedoc/blob/master/Doc/Images/folderGeoJSON.PNG)
5. In the dataset input enter the url for the geoJSON on S3
https://github.com/UGA-ITOSHumanitarianGIS/mapservicedoc/blob/master/Doc/Images/geoJSONS3URL.PNG
![](https://github.com/UGA-ITOSHumanitarianGIS/mapservicedoc/blob/master/Doc/Images/geoJSONS3URL.PNG)
6. Add the geoJSON layer added to the sources to the map by dragging the text over to the map or the layers list.
https://github.com/UGA-ITOSHumanitarianGIS/mapservicedoc/blob/master/Doc/Images/addgeojsonlayer.PNG
![](https://github.com/UGA-ITOSHumanitarianGIS/mapservicedoc/blob/master/Doc/Images/addgeojsonlayer.PNG)

