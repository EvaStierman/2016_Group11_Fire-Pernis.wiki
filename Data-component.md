The Chemical Fire plugin uses different data sets as input. Within the city of Rotterdam we have some data layers that are fixed. Other layers and datasets are created throughout the plugin. 
***
**Input Layers:**<br>

* Layer Buildings <br>
This layer consists of many polygons all having a risk level, substance, danger, and capacity need. For the plugin it is important to know that this data is made up. The idea of this layer is that it only contains buildings which are dangerous. Buildings without danger are deleted to make the plugin faster so it is not taking too long to load the whole buildings layer of Rotterdam. From this layer the location of the fire is selected. For the information display in the first and last tab of the plugin it is important to have the risk level, danger, substances and capacity needed included in the layer. Furthermore, the risk level is later on used to create a selection of Very Toxic, Medium Toxic or Low Toxic buildings. In this way the layer can be divided into three groups, these three layers are created in tab 2. Another field in this layer is the X-, and Y-Coordinates, later on in tab 3, the routes from the fire stations to the fire location use these coordinates.<br> 

Other layers created from this layer are: 
 * Fire Location, which is the selected building
 * Very Toxic, which includes the very toxic and dangerous buildings in the surrounding, this is done by using the utility function selectFeaturesbyExpression. The expression is applied to the risk buildings layer, discussed below.
 * Medium Toxic, which includes the very toxic and dangerous buildings in the surrounding, this is done by using the utility function selectFeaturesbyExpression. The expression is applied to the risk buildings layer, discussed below.
 * Low Toxic, which includes the very toxic and dangerous buildings in the surrounding, this is done by using the utility function selectFeaturesbyExpression. The expression is applied to the risk buildings layer, discussed below.
 * Water Buffer, which is a buffer created of 250m  around the Fire location layer.
 * Buildings Buffer, which is a buffer created of 400m around the Fire location layer.
 * Risk Buildings, which is a polygon layer created by the intersection of the buildings layer with the buildings buffer. It shows the buildings which are in danger in the surroundings of the fire. 

* Layer WaterAccess<br>
This layer consists of points with the location of hydrants. This layer is meant to show the nearest water points to the event. <br>
Other layers created from this layer are: 
 * Nearby water points, which is a layer consisting of water points which are nearby. This layer is created by an intersection of the water access points and the water buffer created from the buildings layer. This layer is created to show the closest water access points to the location of the fire. 

* Layer FireStations <br>
This layer consists of points with the location of fire stations. This layer is meant to show the fire stations of Rotterdam. Later on, in the third tab of the plugin, the routes are calculated to the location of the fire by using this layer as the origin of the routes. Therefore it is important that this layer has a field with names, and X-, and Y-Coordinates. The names are used in the routes calculation to verify which fire stations are used and thus has to be exactly the same as the names provided in the function calculate routes. 

* Map of Rotterdam (Google Maps Layer)


Describe the rationale behind the choice of data for the given scenario.

Describe in specific terms the data component of the SDSS:

type of data used
input format
data (structure) requirements
output format
functions created for data handling
other packages and functions used for data handling (if any)
***

***
