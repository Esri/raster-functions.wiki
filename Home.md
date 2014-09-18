# ArcGIS Raster Functions

Raster function are operations that can be used to process pixels on-the fly. They can be applied to rasters, mosaic datasets or items in a mosaic dataset. Because functions are applied on top of datasets they do not change the original data.
This allows for fast processing and rendering of pixels. Functions can be applied to rasters using several methods. 
If you are applying a function to a raster dataset it be done using the function button in the image analysis window For more information on adding functions to raster datasets take a look at the following [link](http://resources.arcgis.com/en/help/main/10.2/index.html#/Editing_functions_on_a_raster_dataset/009t000001zs000000/). Adding functions to mosaic datasets or items in a mosaic dataset can be done through their respective property windows. For more information on adding functions to mosaic datasets, take a look at the following [link](http://resources.arcgis.com/en/help/main/10.2/index.html#//009t00000045000000). Functions can also be used with image services. They can be published with the image service directly or in a template that can be applied by by the client. 

ArcGIS comes with several out of the box functions that can be used to apply radiometric and geometric processes to rasters. The list of functions available in ArcGIS can be found [here] (http://resources.arcgis.com/en/help/main/10.2/index.html#//009t00000044000000). These functions can be applied individually or combined to create more complex function chains.

# The Python Adapter Function

With ArcGIS it is also possible to create custom functions.  This can be done using the Python adapter function. The Python Adapter function allows users to write image processing algorithms in Python and apply them to mosaic datasets and raster datasets. The Python adapter function can be inserted into a function chain just like any other function. It accepts one of two inputs; a .py file or a .pyd (complied Cython) file. The parameters for the function are controlled within the Python script, therefore end users can simply point to a script and the adapter function interface will be populated.
