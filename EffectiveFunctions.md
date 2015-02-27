
# Key Metadata

Key metadata is the set of well-defined properties of an object. 

--------

#### Raster Dataset 

* ##### DataType

    >`String` 

    Defines the type of the data source associated with the raster. 
    These are the recognized values:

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

   
* ##### AcquisitionDate

    >`DATE`

    TODO

* ##### CloudCover

    >`Float`

    TODO

* ##### SensorName

    >`String`

    TODO

* ##### ProductName

    >`String`

    TODO

* ##### SunAzimuth

    >`Float`

    TODO

* ##### SunElevation

    >`Float`

    TODO

* ##### SensorAzimuth

    >`Float`

    TODO

* ##### SensorElevation

    >`Float`

    TODO

* ##### OffNadir

    >`Float`

    TODO

* ##### BlockName

    >`String`

    TODO

* ##### Variable

    >`String`

    TODO

* ##### Dimensions

    >`String`

    TODO

* ##### StdZ, StdZ_Max

    >`Float`

    TODO

* ##### StdTime, StdTime_Max

    >`DATE`

    TODO

* ##### StdPressure, StdPressure_Max

    >`Float`

    TODO

* ##### StdTemperature, StdTemperature_Max

    >`Float`

    TODO

* ##### Segmented

    >`Boolean`

    TODO

* ##### PerspectiveX

    >`Float`

    TODO

* ##### PerspectiveY

    >`Float`

    TODO

* ##### PerspectiveZ

    >`Float`

    TODO

* ##### Unit

    >`String`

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

* ##### RadianceGain

    >`Float`

    TODO

* ##### RadianceBias

    >`Float`

    TODO

* ##### SourceBandIndex

    >`Integer`

    TODO

* ##### ReflectanceGain

    >`Float`

    TODO

* ##### ReflectanceBias

    >`Float`

    TODO

* ##### ThermalConstant_K1

    >`Float`

    TODO

* ##### ThermalConstant_K2

    > `Float`
    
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
4. Run the following command: <path to python.exe> python python setup.py install.

