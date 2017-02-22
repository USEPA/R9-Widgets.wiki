The RMP Identify widget is designed to display a subset the of the RMP data available for a selected site.  It does not display all available information in the RMP dataset.  Please use RMP*Review to obtain all available information about a given facility's RMP.

**Installation/Setup**

The widget needs to be configured prior to usage but, prior to configuration, the RMP map service needs to be added to the map.  Add https://epa.maps.arcgis.com/home/item.html?id=993eb8c2417a49afa868a076c67d88e0 to the WAB map.  Download a copy of this widget from <a href="https://github.com/USEPA/R9-Widgets/releases/tag/RMP_v1">releases</a>.  Place the widget in the `\client\stemapp\widgets` folder of the Developer Edition of the Esri WAB.  Navigate to the Widget tab of the Web AppBuilder configuration tool for the WebApp you would like to deploy it to.   Add the widget and configure it.  Set the Facility Layer to the All Facilities layer of the RMP service and set the Status Layer to the Admin Refresh Info layer of the RMP service.  Your configuration page should look similar to this:

<a href="rmp-config.png">[[rmp-config.png]]</a>

Click OK, save the configuration and the widget should be ready for use.  

**Usage**

To use the widget turn on the RMP layer group (make sure at least one layer inside the RMP group is also on).  Open the RMP Identify widget and click on one of the facilities.  The widget will either show you a list of facilities if there are several in the nearby area or show you a list of RMPs submitted by that facility.  If there is only one RMP for the selected facility it will take you directly to the information available for that facility. 

Please contact Travis Bock (tbock@innovateteam.com), contractor to R9 GIS Center,  with any questions or issues.  Additionally, you can contact Cheryl Henley (chenley@epa.gov), GIS Coordinator, R9 GIS Center.