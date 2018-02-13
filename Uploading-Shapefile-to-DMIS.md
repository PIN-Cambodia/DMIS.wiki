# **What’s this about?**
This tutorial describes how to upload a new dataset (ESRI shapefile) of IDPoor data to the DMIS portal. It assumes use of the IDPoor dataset _**Link to IDPoor downloader here soon**_, but could the concept could be applied to any dataset.

# **What’s required?**

* QGIS - https://qgis.org/en/site/forusers/download.html
* GeoServer Explorer Plugin for QGIS - https://plugins.qgis.org/plugins/geoserverexplorer/
* DBManager Plugin for QGIS - https://docs.qgis.org/2.14/en/docs/user_manual/plugins/plugins_db_manager.html
* Shapefile ready for publication.
* Optional - For doing more advanced database operations - PgAdmin (PostGres Admin) - https://www.pgadmin.org/


**# Preparing Shapefile & Styling**

* Load the Shapefile into QGIS in a new layer.
* Decide which field you want to symbolize the layer on. (i.e. Poor1HouseHolds, Poor1Poor2Households, etc.). These are created as ‘String’ fields – so we need to deal with this issue later, as Graduated Symbolization can’t handle strings. 
* Some fields will be blank where no data is available. Edit these and enter the value ‘0’. (Note – may fix these issues in the script later on).
* Right click the layer and select ‘Properties – Styles’

**pic** 

* At the top drop down, select ‘Graduated’. For the column, enter the code as below with the function ‘to_int(COLUMN_NAME)’. This converts the string fields into numbers which can be used to symbolize properly. 

**pic**

* Select a colour ramp from the list or manually set your own. Choose a number of classes and a mode. The most logical is ‘Natural Breaks’ which splits the data into ‘natural’ gaps in the data. You can play with other modes that may be more suitable, depending how you want to portray the data. Add a custom level for ‘No Data’ where the values are 0.

**pic**

* Play with other symbolization options, transparency at 25% can look effective on the web map. 

* Open GeoServer Explorer

**pic**
* Create a new catalogue for the PIN DMIS Geoserver. 