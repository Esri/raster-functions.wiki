
# Key Metadata

Key metadata is the set of well-defined properties of an object. 

--------

#### Raster Dataset 

The following key properties are applicable to a raster dataset. 

* ##### DataType

    >`String` 

    Type of the data source associated with the raster. These are the recognized values:

    * `Generic`
    * `Elevation`
    * `Processed`
    * `Thematic`
    * `Scientific`
    * `Vector-U`
    * `Vector-V`
    * `Vector-UV`
    * `Vector-Magnitude`
    * `Vector-Direction`
    * `Vector-MagDir`

* ##### Variable

    >`String`

    The name of the phenomenon being measured by pixel values of the raster. 
    This key property is most likely to be available when `DataType` is `Scientific`. 
    Here are some possible values:

    * `Temperature`
    * `Pressure`
    * `Speed`
    * `Elevation`

* ##### Dimensions

    >`String`

    Names of non-spatial dimensions associated with the raster dataset as a semicolon-delimited string (for example: `StdZ;StdTime`).
    This property is most likely available when `DataType` is `Scientific`.
    The pixels in a raster typically represent measurements associated with a phenomenon (defined by `Variable`) 
    across a geographical region (defined by the extents of the raster) at a particular 'location' in
    a high-dimensional space. Each of those dimensions is also likely available as property of the raster and contains
    the value associated with the obervation. 

* ##### Unit

    >`String`

    The unit of measure associated with the pixel values in the raster dataset.
   

    * `esriInches`
    * `esriPoints`
    * `esriFeet`
    * `esriYards`
    * `esriMiles`
    * `esriNauticalMiles`
    * `esriMillimeters`
    * `esriCentimeters`
    * `esriMeters`
    * `esriKilometers`
    * `esriDecimalDegrees`
    * `esriDecimeters`

    * `esriCelsius`
    * `esriFahrenheit`
    * `esriKelvin`

    * `esriMetersPerSecond`
    * `esriKilometersPerHour`
    * `esriKnots`
    * `esriFeetPerSecond`
    * `esriMilesPerHour`

    Also, the scientific raster type sets the following:
    * `Meters`
    * `Pascals`
    * `ISO8601` (UTC time)

* ##### StdZ, StdZ_Max

    >`Float`

    The value of the vertical dimension standardized to meters above sea-level. 
    The `*_Max` dimension value is available when the phenomenon represented by the raster applies to an interval (a range of values) 
    along the corresponding dimension. 

* ##### StdTime, StdTime_Max

    >`DATE`

    The value of the time dimension standardized to UTC and stored as an 8-byte double encoded as variant/OLE time representing days since/before December 30, 1899. 
    The `*_Max` dimension value is available when the phenomenon represented by the raster applies to an interval (a range of values) 
    along the corresponding dimension. 

* ##### StdPressure, StdPressure_Max

    >`Float`

    The value of the pressure dimension standardized to Pascals. 
    The `*_Max` dimension value is available when the phenomenon represented by the raster applies to an interval (a range of values) 
    along the corresponding dimension. 

* ##### StdTemperature, StdTemperature_Max

    >`Float`

    The value of the pressure dimension standardized to Kelvin. 
    The `*_Max` dimension value is available when the phenomenon represented by the raster applies to an interval (a range of values) 
    along the corresponding dimension. 

* ##### AcquisitionDate

    >`DATE`

    The date and time of scene's acquisition standardized to UTC and stored as an 8-byte double encoded as variant/OLE time representing days since/before December 30, 1899.
    This property is more likely to be available on a raster that represents a aerial or satellite image. 

* ##### CloudCover

    >`Float`

    The estimated percentage (0&ndash;100) of area within a raster covered by clouds.

* ##### SensorName

    >`String`

    TODO

* ##### ProductName

    >`String`

    TODO

* ##### SunAzimuth, SunElevation, SensorAzimuth, SensorElevation

    >`Float`

    TODO

* ##### OffNadir

    >`Float`

    TODO

* ##### BlockName

    >`String`

    TODO

* ##### Segmented

    >`Boolean`

    TODO

* ##### PerspectiveX, PerspectiveY, PerspectiveZ

    >`Float`

    TODO

* ##### Footprint

    >`Polygon`

    TODO
    
    
--------
    
#### Raster Bands

* ##### BandName

    >`String`

    TODO

* ##### WavelengthMin, WavelengthMax

    >`String`

    TODO

* ##### SolarIrradiance

    >`Float`

    TODO

* ##### RadianceGain, RadianceBias

    >`Float`

    TODO

* ##### ReflectanceGain, ReflectanceBias

    >`Float`

    TODO

* ##### SourceBandIndex

    >`Integer`

    TODO

* ##### ThermalConstant_K1, ThermalConstant_K2

    >`Float`

    TODO

# Using Cython

Cython allows for both very fast program execution and tight integration with external C libraries, 
while allowing developers to write code using Python. The primary file used by Cython is .pyx which 
can be compiled into a .pyd. The compiled Cython file can be used directly in python adapter function. 
If you opt to use the compiled Cython (.pyd) file as an input to the python adapter function 
all of your code must reside in the cython file. 


### Setting up Cython**
1. Download Cython from https://pypi.python.org/pypi/Cython.  
2. Extract the files to a location on your computer.
3. Open the command prompt window and navigate to the location of the extracted files.
4. Run the following command: <path to python.exe> setup.py install.

