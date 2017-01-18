**Concept:**<br>
The main part of the plugin screen is filled by a map. The map should give the officer in the control room an oversight of the situation. On the right of the screen there is a panel where the officer can give input. Each step of the process has its own tab. On the lower right corner of each panel will be a confirmation button the proceed to the next step.
The first step of the plugin in selecting the location of the fire. By clicking on the map the officer can select a location. This location can be confirmed by the button the lower right corner.

The next step holds the surroundings of the fire. The officer will be given an overview of the most dangerous chemicals in the surrounding buildings. The potential hazardous areas are categorized by color. Red are most hazardous to Green which is the least hazardous. The officer can select which potential thread he wants the emphasize by selecting the thread. Again the step can be confirmed by the lower right button.

Now the location and the potential hazardous areas are selected the officer receives an overview of the fire stations that are in the Rotterdam area. Furthermore, the capacity of free fire trucks in the fire station is given. Based on the location of the fire, the chemicals in the building and the selected surrounding areas the plugin will give an advise how many fire trucks should be used. 

Once the confirm button is clicked, the plugin will calculate the shortest routes for the different fire trucks to the location of the fire. All the information will be displayed on the big map to give the officer in the control room all oversight needed.
***
**Decisions made by the user:**<br>
There are several decisions which need to be made by the office in the command building. Some examples are:<br>
* Where is the fire located?
* What are the dangers in the building?
* What is stored/located in the surrounding buildings and are there dangerous goods as well?
* How many fire trucks I need to send to the event?
* How many fire trucks are there available?
* Where are these available fire trucks located?
* What is the shortest route from the location of the fire truck to the location of the fire?

***

**Data used in the plugin:**<br>
* Input layers:
 * Chemical Buildings including information about the coordinates, risk level, substances, dangers and fire trucks needed
 * Fire Stations including the coordinates and names
 * Roads
 * Water access points<br>
<br>
* Output layers:
 * Fire Location including information about the coordinates, risk level, substances, dangers and fire trucks needed
 * Very Toxic Buildings including information about the coordinates, risk level, substances, dangers and fire trucks needed in the surrounding very dangerous buildings
 * Medium Toxic Buildings including information about the coordinates, risk level, substances, dangers and fire trucks needed in the surrounding medium dangerous buildings
 * Low Toxic Buildings including information about the coordinates, risk level, substances, dangers and fire trucks needed in the surrounding low danger level buildings
 * Nearby Water Access Points
 * Routes including distance to travel and time it takes to get from the fire station to the location of the fire

***

**Analysis and Visualisation:**<br>
This plugin tries to analyse the level of risk of a fire located in an area where there are a lot of factories located working with substances having high, medium, or low risk level. This is done by a plugin which is easy and quick to use. The user gets an overview of the situation in terms of coloring buildings on risk level. The functions that analyse the different components are discussed in detail in the analysing tab of this wiki. 

***

**Reporting:**<br>
During the run of the plugin, the user gets information about the building on fire, the surrounding buildings and the number of trucks going to the event. Also a route is calculated for the fire trucks going to the event. A brief summary of the whole event is given in the last tab of the plugin. In this way we inform the officer in the command tower what has to be done.