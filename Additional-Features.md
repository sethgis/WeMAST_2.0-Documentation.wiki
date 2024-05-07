Additional Features that have been added to the WeMAST geoportal include:
1. **Custom Polygon**
2. **Custom Shapefile**
3. **Geocoding & Reverse Geocoding**
4. **Time Series Monitoring**
5. **Visualization of mobile data**
6. **User Profile**

#  Custom Polygon
In addition to a user visualizing a layer for a whole basin, the user can also draw a custom polygon using the draw control on the layer and get a layer that is clipped to the drawn polygon.
### Steps
1. Request a layer for a specific basin
2. Draw a polygon on the layer using the draw polygon control
3. The layer will be clipped to the drawn polygon


![Group 14custom_polygon](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/8edea5ae-3541-4d5b-9b6a-11ae01fa4001)

### Statistics for custom polygon
Statistics for Land Use Land Cover and Fire Confidence layer.
![image](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/84539a8d-d9c1-4d8e-b0cc-675abbf5d3a6)

![image](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/dbc16896-2536-481a-b1bf-6ff493065f61)


#  Custom Shapefile
Just like the custom polygon, the user can also upload a custom shapefile using the using the upload shapefile tool and get a layer that is clipped to the custom shapefile.
### Steps
1. Request a layer for a specific basin
2. Upload a shapefile of your choice to the map using the upload shapefile control
3. Click submit. The uploaded shapefile will be loaded on the map alongside the layer will be clipped to the drawn polygon



![Group 17bvi_upload](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/97953660-3644-46ae-9710-c93e4b903832)


### Statistics for custom shapefile
Statistics for custom shapefile for Land Use Land Cover and Fire Confidence layer.
![image](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/10d234b4-0b67-4eb8-817d-421bbaf32846)


![image](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/f58643f4-beea-4302-85b8-5f15f03708af)




# Timeseries Monitoring
The time series aspect can also be visualized as a line graph.
### Steps 
1. Request a layer for a specific basin
2. Click on the layer; a point marker will be added to the map and values for the layer will be generated for a number of years, i.e from the year 2016 to 2022.
3. These values are represented as a line graph on the statistics panel
4. To visualize timeseries data for another point, click on another point on the map. The statistics will change dynamically


 Vegetation Cover Timeseries
![ndvi_timeseries](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/e92ff739-7063-4ae9-9def-8fb9e7a849cc)

Soil Moisture Index Timeseries
![smi_timeseries](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/9956bee5-c354-4241-a78f-3faa78546bbb)


# Geocoding
One of the new features added to the second phase of the WeMAST platform is the geocoding feature. Geocoding is the process of transforming place names or addresses to coordinates of latitude and longitude. This feature enables the user to do both geocoding and reverse geocoding in that they can search an area by name or coordinates and the area will be added to the map. This will enable the user to visualize and draw insights for a specific indicator for a specific area of their choice
### Steps
1. Request a layer for a specific basin
2. Search for an address of your choice on the geocoding control
3. Click on the option that will be autocompleted. A point marker will be added to the map.

![image](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/ab4d17ea-bdcb-4c94-9036-d6ac401e7c08)

# Reverse Geocoding
In addition to searching for a place by placename, a user can also search for a place using coordinates. This is known as reverse geocoding. 
### Steps
1. Request a layer for a specific basin
2. Enter the coordinates for an address of your choice on the geocoding control and press enter
3. A point marker will be added to the map.

![image](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/25d7c9c1-cca1-4e06-865b-6ec5a7573f94)

![image](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/24a81b4f-f8a0-4c62-9af2-91ad426fb20b)


# Visualization of Mobile Data
Data collected by the mobile app is visualized on the map as points, with popups displaying the attribute data, such as the basin, wetland, sub-indicator and a picture of the basin.

![image](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/24c8e95e-68d3-4a1f-9720-aef81bb7cc84)


# User Profile
This page shows the user profile and the data thy have collected using the mobile application once they have logged in. The data is summarized in a table, having their name, email, role, status and actions to download the collected data as a shapefile.
![image](https://github.com/sethgis/WeMAST_2.0-Documentation/assets/78821329/149bff71-67af-491f-96fb-c941545431ed)




