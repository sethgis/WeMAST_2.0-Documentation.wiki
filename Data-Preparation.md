Monitoring and assessing the wetland and basin conditions, extents, and trends require data preparation and computation integrity. 
This depends on the use of desired data sets, prepared and visualized in a format that is easily interpreted. The outputs generated depends on the input data, thus, it is vital to input well-preprocessed data in order to visualize a favorable output.

This report is therefore intended to provide a guide to the data preparation and outline the processing chain requirements and visualization procedures. 
Wetland monitoring and assessment are dependent on the satellite imagery products termed as sub-indicators that are computed from the combination of specific multi-spectral bands. The desired band combination is used in computations to produce the desired output. The desired products are then uploaded into the WeMAST GeoServer, whereby they are made accessible to the client upon request, in form of Geovisualised maps, charts, time-series data, statistics as well as tabulated Metadata. 

Few in-situ computations are however applied in the backend system to generate real-time monitoring and assessment results such as burnt areas, flooded zoned areas, vegetation cover, and land use land cover change maps based on the availability and temporal frequency of the datasets.
The WeMAST geoportal system is envisioned to provide monitoring and assessment baseline information for the 4 major basins together with the existing wetland areas within the sub-basins. The basins are the Zambezi, Cuvelai, Limpopo and Okavango.

The sub-indicators applied in monitoring wetland and basin conditions are largely categorized into three, in order to capture the sustainable use of the basin resources while assessing their sensitivity, exposure as well as resilience on their continuous use.
The sub-indicators that are used to study the above conditions are listed below, with their procedures discussed in the [Data Preparation Manual](https://drive.google.com/file/d/1yDdZSvnr14I5uU0nMDh77FSQfpqN5N50/view?usp=sharing)
	


*       Land Use Land Cover
* 	Vegetation Phenometrics 
* 	Water Extent 
* 	Wetland Inventory 
* 	Water Quality Indicators 
* 	Flood Mapping 


Data Uploading
=======================================================================================================
Generally, after acquisition and the subsequent steps of data preparation, the next step is to upload the document to the database.
In our case, this privilege belongs to the system administrators, who have the role of preparing data as soon as they are available, and later uploading the same to the system

Data Downloading
=======================================================================================================

Since we have users who are interested in analysis and understanding the data that is used to develop and generate the various outputs, the linkage to the backend is therefore provided for the system.
The users can access the data in the backend using the available QGIS plugin linkage or download the raw file as showcased in the system.
This will allow for the user to do further analysis if need be. 
However, the user can also access the data from the system from the end by clicking the download button as shown below.



![Data download](https://github.com/sethgis/WeMAST_LTG2-Documentation/blob/59572125ff83ae8b97cbba2aae4b723e285295b9/Images/download%20data.JPG)






