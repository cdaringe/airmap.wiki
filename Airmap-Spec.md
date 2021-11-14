* The airmap shall accept as input a URL to a google sheet, and render a MapBox map on the /map page
* On /map load, the map shall zoom into the bounding box of coordinates captured by the data in the URL
* The data URL shall be host a spreadsheet of one of the following formats:
  * Pocket Labs mobile data capture (link to format, if available)
  * TVOC?? format? (link to format, if available)
* The /map page shall detect Pocket Labs format by doing XYZ??
* The /map page shall detect TVOC format by doing XYZ??
* The /map page should indicate to the user the device detected by rendering XYZ??
* The /map page shall, on Pocket Labs format detection, read all tables and include only XZY data in the dataset used to render the map
* The /map page shall support defacto MapBox functionality, such as pan/zoom with mouse gestures
* The /map page shall support clicking data points to render XYZ???
