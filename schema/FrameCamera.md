# Frame Camera Raster Type


--------

#### FRAMES table

* ##### Raster

    > `Required`. `String`.

    This is the path to the image file/raster dataset or Raster Field if the Frames table is a feature class with Raster field or raster catalog.
   
* ##### CameraID 

    > `Required`. `String`.

    This is the unique string key to match the value of the `CameraID` field in the Cameras table where the interior orientation parameter is stored.
    

* ##### PrespectiveX

    > `Required`. `Float`.

    X-coordinate of the perspective center in ground coordinate system. Currently geographic coordinate system units are not supported.

* ##### PrespectiveY

    > `Required`. `Float`.

    Y-coordinate of the perspective center in ground coordinate system. Currently geographic coordinate system units are not supported.

* ##### PrespectiveZ

    > `Required`. `Float`.

    Z-coordinate of the perspective center in ground coordinate system. Currently geographic coordinate system units are not supported.

    
    
    
    
    
    
    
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
    
#### CAMERAS table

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

    