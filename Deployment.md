##Python raster function deployment

### ArcGIS Desktop

Distributing Python raster functions to other ArcGIS desktop users requires that they install any 3rd party Python libraries used by that particular function.  Make sure you install the library associated with the proper python version.  For any ArcGIS 10.x version the Python version is 2.7.

Two methods can be used when referencing a Python raster function from a raster function template (.rft) in ArcGIS desktop.   

1. Reference python scripts using relative paths names in the associated rft.  For example: 
…\functions\templates\template.rft.xml
...\functions\scripts\script.py 
Relative paths do not work when raster function template pointing to a python file is attached to a mosaic dataset.  In this case you will need to change the path using the repair mosaic dataset paths geoprocessing tool. 

2. Reference python scripts using the ‘well known home folder’.  This requires the developer to reference Python scripts using the following syntax in the associated rft:
[functions]Custom\custom1\script.py 

As a user you will need to place the Python script associated with the template and place it into the “well-known home folder” in your ArcGIS desktop install location.  When a user opens uses the rft, the software will automatically look in this location for the associated Python script. The “well-known home folder” is located at:

\Program Files(x86)\ArcGIS\Desktop10.5\Resources\Raster\Functions

Do not install your custom functions into the system folder within the “well-known home folder”. This is reserved for system functions. You will need to create a sibling folder. For example: 

\Program Files(x86)\ArcGIS\Desktop10.5\Resources\Raster\Functions\Custom\custom1
This second method is recommended over relative paths since it will work for both ArcGIS Server and Pro deployment as well.

### ArcGIS Pro

Distributing Python raster functions to other ArcGIS Pro users requires that they install any 3rd party Python libraries used by that particular function.  Make sure you install the library associated with the proper python version.  For ArcGIS Pro the Python version is 3.4. 

If you are referencing a Python raster function from a raster function template (.rft), you need to ensure that the Python file is being referenced using the well the ‘well known home folder’.  This requires the developer to reference Python scripts using the following syntax in the associated rft:

[functions]Custom\custom1\script.py 

As a user you will need to place the Python script associated with the template into the “well-known home folder” in your ArcGIS desktop install location.  When a user opens uses the rft, the software will automatically look in this location for the associated Python script. The “well-known home folder” is located at:

\Program Files\ArcGIS\Pro\Resources\Raster\Functions

Do not install your custom functions into the system folder within the “well-known home folder”. This is reserved for system functions. You will need to create a sibling folder. For example: 

\Program Files\ArcGIS\Pro\Resources\Raster\Functions\Custom\custom1

If the raster function template and python file are both placed in the custom folder they will automatically show up in the Raster Functions pane.  The subfolder after \Custom will be used as the sub category in the function pane. For example:
If you use the following folder structure 

\Program Files\ArcGIS\Pro\Resources\Raster\Functions\Custom\custom1

The Custom category of the Raster Functions pane will look like this:

![pro pane](https://github.com/Esri/raster-functions/blob/master/images/rasterpane.png)

Custom function folders will be denoted with [ ] square brackets in the function pane. These folders are not editable in the Pro application. They are only manageable through windows explorer. If changes are made to these folders, you will need to restart Pro in order to refresh the function pane.   

### ArcGIS Server

Deploying a Python raster Function with an image service on ArcGIS server requires similar setup to that of ArcGIS desktop.  When installing the libraries associated with a particular Python Raster function the Python version will be the same (2.7), however, you will need to ensure that you install the 64 bit version of the libraries.   
Prior to publishing the service with the associated Python raster you need to make sure that the user that is logged into your ArcGIS service has access to folder containing the Python files.   This service can be accessed through ‘control panel > administrative tools > services’.  

If a Python raster function is being pushed to the server from the client side as a standalone raster function template or a template attached to a mosaic dataset the Python script will not be sent with it. This was done in order to prevent potentially malicious code from being published to a server.  As a server administrator you will need to acquire the Python script associated with the template and place it into the “well-known home folder” on the server.  When the template is published ArcGIS server will automatically look in this location for the associated Python script. The “well-known home folder” is located at:

installdir\Program Files\ArcGIS\Server\Resources\Raster\Functions

Do not install your custom functions into the system folder within the “well-known home folder”. This is reserved for system functions. You will need to create a sibling folder. For example: 

installdir\Program Files\ArcGIS\Server\Resources\Raster\Functions\MyCustomFunctions
