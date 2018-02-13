# **What’s this about?**
This tutorial describes how to upload a new dataset (ESRI shapefile) of IDPoor data to the DMIS portal. It assumes use of the IDPoor dataset _**Link to IDPoor downloader here soon**_, but the concept could be applied to any dataset.

# **What’s required?**

* QGIS - https://qgis.org/en/site/forusers/download.html
* GeoServer Explorer Plugin for QGIS - https://plugins.qgis.org/plugins/geoserverexplorer/
* DBManager Plugin for QGIS - https://docs.qgis.org/2.14/en/docs/user_manual/plugins/plugins_db_manager.html
* Shapefile ready for publication.
* Optional - For doing more advanced database operations - PgAdmin (PostGres Admin) - https://www.pgadmin.org/

# **Helpful Links**
**PIN GeoServer** (amazon ubuntu instance)
http://ec2-13-250-26-33.ap-southeast-1.compute.amazonaws.com/geoserver/web/

# **Preparing Shapefile & Styling**

* Load the Shapefile into QGIS in a new layer.
* Decide which field you want to symbolize the layer on. (i.e. Poor1HouseHolds, Poor1Poor2Households, etc.). Select a graduated symbol type. (Note, some symbology is restricted to datatypes. i.e. Graduated Symbology can only be used on Integers/Numbers) 
* 'No Data' values should be established, in this case, the script enters '0' when no data is present. Otherwise the risk is that some data may not be displayed at all (i.e. it doesn't fit into a classification category)
* Right click the layer and select ‘Properties – Styles’

[[/images/p1.png|PIC1]]

* At the top drop down, select ‘Graduated’ and choose a column to display with.

[[/images/p2.png|PIC2]]

* Select a colour ramp from the list or manually set your own. Choose a number of classes and a mode. The most logical is ‘Natural Breaks’ which splits the data into ‘natural’ gaps in the data. You can play with other modes that may be more suitable, depending how you want to portray the data. Add a custom level for ‘No Data’ where the values are 0.
[[/images/p3.png|PIC3]]

* Play with other symbolization options, transparency at 25% can look effective on the web map. 

* Open GeoServer Explorer
[[/images/p4.png|PIC4]]

* Create a new catalogue for the PIN DMIS Geoserver. 
[[/images/p5.png|PIC5]]

* Once connected, right click on the PIN Geoserver catalog and select Publish Layer
[[/images/p6.png|PIC6]]

_**Important:** Make a note the layer name – this will be entered into the database later and must match the name added to GeoServer._

[[/images/p7.png|PIC7]]

[[/images/p8.png|PIC8]]
