Hello! COD Service Documentation here. 

This page is dedicated to using COD Map Services in a variety of platforms. For more information on CODs visit the [UN OCHA COD Overview](https://humanitarian.atlassian.net/wiki/spaces/imtoolbox/pages/42045911/COD+Overview) and or the [IASC Guidelines CODS](https://drive.google.com/file/d/0Bwi3ZUNYgF17aFp0TnRBM29BbUE/view) pages.

# **July 1, 2019**


Just added: Centroids for Admin boundaries with decimal degrees geographic coordinates in an AdminPoints layer is now available. This was requested for use in visualization tools, reports or web or mobile applications. For example:

The Congo AdminPoints layer 

found here: [GISTMaps Congo Service Layer](https://gistmaps.itos.uga.edu/arcgis/rest/services/COD_External/COG_pcode/MapServer/4)

which may show centroids points in ArcGIS Online or other GIS application may show in Google Sheets:

![Congo AdminPoints Centroid in Google Sheets](https://github.com/UGA-ITOSHumanitarianGIS/mapservicedoc/blob/master/Doc/Images/CongoCentroidSheet.PNG)

## **How do you do this?**

1. Create a new Sheet in Google Sheets
2. In the first cell enter a function call and url to the service. You can enter the following text to include the entire layer:

=ImportJSON("https://gistmaps.itos.uga.edu/arcgis/rest/services/COD_External/COG_pcode/MapServer/4/query?where=OBJECTID+%3E+0&text=&objectIds=&time=&geometry=&geometryType=esriGeometryEnvelope&inSR=&spatialRel=esriSpatialRelIntersects&relationParam=&outFields=&returnGeometry=true&returnTrueCurves=false&maxAllowableOffset=&geometryPrecision=&outSR=&returnIdsOnly=false&returnCountOnly=false&orderByFields=&groupByFieldsForStatistics=&outStatistics=&returnZ=false&returnM=false&gdbVersion=&returnDistinctValues=false&resultOffset=&resultRecordCount=&queryByDistance=&returnExtentsOnly=false&datumTransformation=&parameterValues=&rangeValues=&f=pjson","","NoInherit,noTruncate")

3. Choose Tools from the Google Sheets menu and click on the Script Editor option (this opens up another browser window).

4. Replace the text on the page with the code from [Trevor Lohrbeer's code referenced from Tao Ren's blog](https://raw.githubusercontent.com/touren/YouTube_API/master/importJSON.gs)

5. Rename the .gs file ImportJSON.gs (try renaming the project first by right clicking and choosing rename).

6. Activate the tab with your new spreadsheet. The cell should now say "Loading...".

7. If the sheet is not refreshed then refresh the page manually. The data will show in the sheet as in the image above.

## **TIP**

Save a template of the sheet for access on mobile devices. The Google Sheets version as of July 2019 does not support scripting, but will support editing so if your script is loaded in your template then all you need to do is switch the rest url in the cell with the ImportJSON reference and you viola! you have new data from the service loaded in your sheet on your mobile phone.



