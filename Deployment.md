##Python raster function deployment

### ArcGIS Desktop

Distributing Python raster functions to other ArcGIS desktop users requires that they install any 3rd party Python libraries used by that particular function.  Make sure you install the library associated with the proper python version.  For any ArcGIS 10.x version the Python version is 2.7.

If you are referencing a Python raster function from a raster function template (.rft), you need to ensure that the Python file is being referenced using relative paths names.  This allows for distribution of function templates and associated python files with ease.    

Relative paths do not work when raster function template pointing to a python file is attached to a mosaic dataset.  In this case you will need to change the path using the repair mosaic dataset paths geoprocessing tool. 

### ArcGIS Pro

Distributing Python raster functions to other ArcGIS Pro users all requires that they install any 3rd party Python libraries used by that particular function.  Make sure you install the library associated with the proper python version.  For ArcGIS Pro the Python version is 3.4. \
If you are referencing a Python raster function from a raster function template (.rft), you need to ensure that the Python file is being referenced using relative paths names like you would in ArcGIS desktop. 


### ArcGIS Server
Deploying a Python raster Function with an image service on ArcGIS server requires similar setup to that of ArcGIS desktop.  When installing the libraries associated with a particular Python Raster function the Python version will be the same (2.7), however, you will need to ensure that you install the 64 bit version of the libraries.   
Prior to publishing the service with the associated Python raster you need to make sure that the user that is logged into your ArcGIS service has access to folder containing the Python files.   This service can be accessed through ‘control panel > administrative tools > services’.  

If a Python raster function is being pushed to the server from the client side as a standalone raster function template or a template attached to a mosaic dataset the Python script will not be sent with it. This was done in order to prevent potentially malicious code from being published to a server.  As a server administrator you will need to acquire the Python script associated with the template and place it into the “well-known home folder” on the server.  When the template is published ArcGIS server will automatically look in this location for the associated Python script. The “well-known home folder” is located at:

_installdir\Program Files\ArcGIS\Server\Resources\Raster\Functions_

Do not install your custom functions into the system folder within the “well-known home folder”. This is reserved for system functions. You will need to create a sibling folder. For example: 

_installdir\Program Files\ArcGIS\Server\Resources\Raster\Functions\MyCustomFunctions_
