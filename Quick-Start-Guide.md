To start and use this plugin several steps need to be taken. They are described below.

Technical steps:<br>

1. Download the Chemical Fire zip-folder and unzip it to your plugin directory in QGIS.

2. Install the plugin, called ChemicalFire in your Manage and Install plugins option under the plugin button in QGIS. 

3. Once installed, this logo should appear ![](https://raw.githubusercontent.com/EvaStierman/2016_Group11_Fire-Pernis/master/Images/logo.JPG). Click the logo and have fun!
***
**Tab 1:**<br>
Once you clicked the button to start the plugin, the scenario is automatically loaded in the Interface. The interface should look like this:
![](https://raw.githubusercontent.com/EvaStierman/2016_Group11_Fire-Pernis/master/Images/picture1.JPG)
It gives an overview of the area with the layers buildings, fire stations, water access points and roads. As you can see, there are two buttons, the yellow button to select a location and a button to confirm the location and go to the next tab, these are highlighted in red and blue respectively in the image below. 
![](https://raw.githubusercontent.com/EvaStierman/2016_Group11_Fire-Pernis/master/Images/tab1_modified.jpg)
Once you have clicked the yellow button with the plus-sign, the select feature tool in QGIS is activated and it is possible to select a building in which the fire is located. Once the building is selected, information about the risk level of the building and the substances with their dangers are given in the information panel. For this case, RiskLevel 3, Substances: Methane, Dangers: Flammable. It also gives an advised number of fire trucks that need to go to the location, in this case, 10. When this is done, the Confirm location button is clicked and we go to the next tab as shown below. <br>
<br>
**Tab 2:**<br>
This tab gives a zoomed in overview of the fire location in more detail. Other buildings in the surrounding are highlighted in red, yellow, and green to show their risk level. Red, risk level 3, means high risk, yellow, risk level 2, means medium risk level, and green, means risk level 1, which indicates no or low risk level.
![](https://raw.githubusercontent.com/EvaStierman/2016_Group11_Fire-Pernis/master/Images/tab2_modified.jpg)
In the tab the surrounding buildings with their information are given in the tables in this tab. In this way the firefighters are advised about the dangers in the surrounding buildings and might even change their plans according to save other dangerous buildings first. As you can see there are 4 buttons in this tab, three gray plus-buttons highlighted in black and one confirm toxics button highlighted in blue. The gray buttons can turn on the layers according to their risk level. The confirm toxics button sends you to the next tab again as shown below. <br>
<br>
**Tab 3:**<br>
In this tab the fire stations with their capacity in the area of Rotterdam are shown, see the picture below. There are 5 fire stations of which the officer can choose. The two text boxes on the bottom of the tab show how many fire trucks there are advised to go to the fire, and how many fire trucks the officer has selected. 
![](https://raw.githubusercontent.com/EvaStierman/2016_Group11_Fire-Pernis/master/Images/tab3_modified.jpg)
You can select a fire station and the number of trucks by choosing a number in this spin boxes behind the names of the fire stations. Once you have selected the right amount of fire trucks you can click on Confirm Fire Stations, highlighted in blue, to go to the next and last tab as shown below. <br>
<br>
**Tab 4:**<br>
The last tab gives an overview of what has happened. The button Confirm Fire Stations from the previous tab activated a route calculation from the selected fire stations to the location of the fire. These routes are shown in purple on the map, see picture below. Furthermore, information is given about the location of the fire in information box 1, about the surrounding buildings in information box 2, and information about the number of trucks going to the event in information box 3. In this way we create a clear overview for the office about the fire and the action need to be taken.
![](https://raw.githubusercontent.com/EvaStierman/2016_Group11_Fire-Pernis/master/Images/tab4_modified.jpg)
In this tab there is only one button, Restart highlighted in blue, this is meant to restart the whole scenario and brings you back to the first tab again. You can also see that it is possible to go to a previous tab by choosing the tabs on the side of the plugin highlighted in black.

