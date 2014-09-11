**The Python adapter function**
The Python Adapter function allows users to write image processing algorithms in Python and apply them to mosaic datasets and raster datasets as on-the-fly raster functions.  The Python adapter function can be inserted into a function chain just like any other function. The Python adapter function accepts one of two inputs; a .py file or a .pyd (complied Cython) file.  The parameters for the function are controlled within the Python script, therefore end users can simply point to a script and the adapter function interface will be populated.  

**Writing a Python adapter script**
The python adapter script contains a series of methods and that allow you to create image processing functions as well read/write raster and band properties. At a minimum the python adapter function requires 5 methods ( _init_, getParameterInfo, getconfiguration , updateRasterInfo and updatePixels).
 The following is a list of available methods:
**Method Descriptions**
_init_() 	This function must be implemented to initialize properties used by this Raster Function.
getParameterInfo()	This method returns information on each parameter to your function as a list of dictionaries.
getConfiguration()	This method may be implemented to configure the input to the python adapter function based on scalar values received for the _init_ method
updateRasterInfo ()	This method can be implemented to modify output rasterInfo
updatePixels ()	This method may be implemented to perform actual pixel manipulation. It will contain the algorithm 
updateKeyMetadata	This method can update dataset-level or band-level key metadata.
isLicensed()	This method, if defined, indicates whether this python raster function is licensed to execute.  This method is invoked soon after the function object is constructed.

** _init_() method** 
The _init_() method is a constructor function that initializes the properties of the python adapter function.  The function name as well as the inputs are defined by the attributes of the self object. The name attribute is used to set the name of the function in the chain and in the general tab of function interface. The description attribute is used to set the description in the general tab of the function interface.


**getParameterInfo() method**
This method is comprised of a list of dictionaries where each entry in the list corresponds to an input parameter and description. Each parameter requires its own dictionary. Each dictionary requires 5 key values.  The following table contains the 5 keys values and their data types.
Key value name	type		description
name	string	Name of the variable.  This will be used to reference the variable in subsequent methods  
datatype	coded value
0:  floating point number
1:  string
2: raster
3: boolean
4: list of rasters
5: list of floating point numbers	A coded value representing the input data type.
value	string	The default value for the parameter.
displayname	string	The parameter name that will be displayed on the function interface.
domain	string	Indicates the set of allowed values for this parameter. 
If specified, the property page shows a drop-down list pre-populated with these values.  This attribute is applicable only to string parameters.
required	boolean	Boolean indicating whether or not the parameter value is required.

 
























The following is an example of the _init_() method.  In this scenario we are creating two tool parameters. The first parameter is a raster and the second is the band as a floating point number. 
 

**getConfiguration() method**
This method can manage how the output raster is pre-constructed gets.   If defined, it controls aspects of parent dataset based on all scalar (non-raster) user inputs. It's invoked after .getParameterInfo() but before .updateRasterInfo().
*Needs work


**updateRasterInfo() method**
The bind method initializes the function using the arguments object and prepares the function for processing pixels. Input raster info and scalar values are given to this method and it returns output raster info.  No pixel values are sent or returned from this method. The output raster properties can be set in this method as well. Each key in the output raster dictionary must contain the name of the output followed by _rasterinfo and the key.  The following code sample demonstrates how output raster properties can be set using output_rasterinfo in the bind method. 
 

The following table contains a list of the key properties that can be set for the output raster. 
Keys of the [output_rasterinfo][rasterinfo] dictionary
Property name	Type	Description
rasterAttributeTable	[Tuple(PyString + Tuple(PyStrings))] 	Tuple(String, Tuple(Strings)) : A tuple of a string representing the path of the attribute table, and another tuple representing field names.
bandCount	[PyInt] 	Integer representing the number of bands in the raster.
cellSize	[Tuple(PyFloats)] : 	Tuple(2 x floats) representing cell-size in the x- and y-direction.
colormap	[Tuple(numpy.ndarrays)] : 	Tuple(ndarray(int32), 3 x ndarray(uint8)) A tuple of four arrays where the first array contains 32-bit integers corresponding to pixel values in the indexed raster. The subsequent three arrays contain unsigned 8-bit integers corresponding to the Red, Green, and Blue components of the mapped color. The sizes of all arrays must match and correspond to the number of colors in the RGB image.
extent	[Tuple(PyFloats)] : 	Tuple(4 x floats) representing XMin, YMin, XMax, YMax values of the map coordinates.
geodataXform	[PyString] 	 XML-string representation of the associated XForm between native image and map coordinate systems.
histogram	[Tuple(numpy.ndarrays)] 	Tuple where each entry is an array of histogram values of a band.
levelOfDetails	[PyInt] 	The number of level of details in the input raster.
nativeExtent	[Tuple(PyFloats)] 	Tuple(4 x floats) representing XMin, YMin, XMax, YMax values of the native image coordinates.
nativeSpatialReference	[PyInt]	Integer representing the EPSG code of the native image coordinate system.
noData	TODO 	TODO
origin	[Tuple(PyFloats)] 	Tuple of (x,y) coordinate corresponding to the origin.
pixelType	[PyString]	String representation of pixel type of the raster. These are the allowed values: {'t1', 't2', 't4', 'i1', 'i2', 'i4', 'u1', 'u2', 'u4', 'f4', 'f8'}
http://docs.scipy.org/doc/numpy/reference/arrays.interface.html
resampling	[PyBool]	Enables resampling
spatialReference	[PyInt] 	Int representing the EPSG code of the raster's map coordinate system.
bandSelection	[PyBool]	Enables band selection.
statistics 	[Tuple(PyDicts)] 	Tuple of statistics values. Each vale is a dictionary containing the following attributes for each band.
statistics.minimum	[PyFloat] 	Minimum pixel value.
statistics.maximum           	[PyFloat] 	Maximum pixel value.
statistics.mean              	[PyFloat]	Mean pixel value.
statistics.standarddeviation 	[PyFloat]	Standard Deviation.
statistics.skipfactorx       	[PyInt] 	Number of rows to skip.
statistics.skipfactory       	[PyInt] 	Number of Columns to skip.

**updatePixels() method**
This method performs the actual processing of pixels, which are provided in the form of a pixel block. Referencing a pixel block can be done by using the raster name from the _init_() method followed by _pixelblock. 
It is recommended that you use numpy/scipy when performing math functions on arrays. These Python modules provide common mathematical and numerical routines in pre-compiled, fast functions. This will improve overall performance of the Python adapter function.  The following code sample demonstrates an implementation of NDVI in the read() method of the Python adapter function. The input pixel block as well as the infrared and near infrared bands are defined.   

 





**updateKeyMetadata() method**
  This method can update dataset-level or band-level key metadata. When a request for a dataset's key metadata is made, this method (if present) allows the python raster function to invalidate or overwrite specific requests.

*Needs work*






Using Cython with the Python adapter function
Cython allows for both very fast program execution and tight integration with external C libraries, while allowing developers to write code using Python.  The primary file used by Cython is .pyx which can be compiled into a .pyd. The compiled Cython file can be used directly in python adapter function. If you opt to use the compiled Cython (.pyd) file as an input to the python adapter function all of your code must reside in the cython file. 

 

**Setting up Cython**
1.	Download Cython from https://pypi.python.org/pypi/Cython.  
2.	Extract the files to a location on your computer.
3.	Open the command prompt window and navigate to the location of the extracted files.
4.	Run the following command: <path to python.exe> python python setup.py install.

