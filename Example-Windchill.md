# Step-by-step: The Windchill Raster Function

In this section, we explore the key steps involved in creating a simple raster function 
that relies on two rasters to compute its results.  We'll construct and compute a 
raster representing [wind chill](http://en.wikipedia.org/wiki/Wind_chill) using two input 
rasters that represent air temperature and wind-speed.
 
---------------------------------------

First, let's examine the [Windchill](https://github.com/Esri/raster-functions/blob/master/functions/Windchill.py) 
[Python module](https://docs.python.org/2/tutorial/modules.html).

```Python
import numpy as np

class Windchill():

    def __init__(self):
        self.name = "Wind Chill Function"
        self.description = "This function computes wind chill on the Fahrenheit scale given wind speed and air temperature.
```

We imported the [NumPy package](http://www.numpy.org) to enable the use of multidimensional arrays.
Then, we define a [class](https://docs.python.org/2/tutorial/classes.html) that encapsulates the behavior and state of our Python raster function. 
Unless you plan to house multiple raster functions in this one module, I'd recommend that your class name match your module name.

Next, we define the [`__init__()` method](https://docs.python.org/2/reference/datamodel.html#object.__init__) that allows
us customize our function object (a specific instance of our Windchill class) as soon as it's created.

Here, we are setting the `name` and `description` attributes of the object using the 
[self variable](https://freepythontips.wordpress.com/2013/08/07/the-self-variable-in-python-explained) 
that represents a newly created instance.  

These two attributes of a python raster function object are recognized by ArcGIS as 
short and long descriptors of our raster function. 

---------------------------------------

Now, we define a method that describes the input parameters to our raster function. 
The details of this method are described [here](https://github.com/Esri/raster-functions/wiki/PythonRasterFunction#getparameterinfo).

```Python
    def getParameterInfo(self):
        return [
            {
                'name': 'temperature',
                'dataType': 'raster',
                'value': None,
                'required': True,
                'displayName': "Temperature Raster",
                'description': "A single-band raster where pixel values represent ambient air temperature in Fahrenheit."
            },
            {
                'name': 'ws',
                'dataType': 'raster',
                'value': None,
                'required': True,
                'displayName': "Wind-speed Raster",
                'description': "A single-band raster where pixel values represent wind speed measured in miles per hour."
            },
        ]
```

We need only two things from outside: both rasters. We indicate that using the `dataType` attribute of each parameter. 
And, here, these parameters are represented by keywords `temperature` and `ws`.
We'll use keywords to interact with various aspects of these input rasters later in our function. 
The `description` appears as tooltip in most applications that interact with our function providing users with meaningful context 
against each parameter.

---------------------------------------

Next, we define a function that controls how the input rasters are read *and* how the output raster gets pre-constructed by ArcGIS.

```Python
    def getConfiguration(self, **scalars):
        return {
          'inheritProperties': 4 | 8,               # inherit all but the pixel type and NoData from the input raster
          'invalidateProperties': 2 | 4 | 8,        # invalidate statistics & histogram on the parent dataset because we modify pixel values. 
          'inputMask': False                        # Don't need input raster mask in .updatePixels(). Simply use the inherited NoData. 
        }
```

This method is described [here](https://github.com/Esri/raster-functions/wiki/PythonRasterFunction#getconfiguration) in detail.

---------------------------------------

By now, ArcGIS has all the parameters from us (via `getConfiguration()`) on how the input rasters will be read and 
how output raster will be constructed. ArcGIS loads the input rasters and gathers information associated with each of those input rasters. 
It also collects the user-specified value associated with each non-raster input parameter. All this information is placed in a Python dictionary and 
supplied to us via the `updateRasterInfo()` method with the expectation that we'll deliver the gory details of the output raster. 

In this example, there are no non-raster inputs and we need no additional information from our input rasters 
in order to update output raster information. 

```Python
    def updateRasterInfo(self, **kwargs):
        kwargs['output_info']['bandCount'] = 1      # output is a single band raster
        kwargs['output_info']['statistics'] = ()    # we know nothing about the stats of the outgoing raster. 
        kwargs['output_info']['histogram'] = ()     # we know nothing about the histogram of the outgoing raster.
        kwargs['output_info']['pixelType'] = 'f4'   
        return kwargs
```

This method is described [here](https://github.com/Esri/raster-functions/wiki/PythonRasterFunction#updaterasterinfo) in detail.

---------------------------------------

All this work was in preparation for one function: `updatePixels()`. It's expected to deliver pixels of the output raster as efficiently as possible, 
given:

  - information on all input rasters and user-specified values of all scalar parameters (in `updateRasterInfo()`), 
  - applicable values derived from those pieces of information,  and
  - pixels of the input rasters (supplied as arguments to the `updatePixels()` method).

Pixels are transferred between Python and ArcGIS using [NumPy arrays](http://docs.scipy.org/doc/numpy/reference/arrays.html).
In this example, we reference the two pixel blocks from the two input rasters made available to us via the pixelBlocks dictionary using 
`ws_pixels` and `temperature_pixels` as key. The first part of each key corresponds to the name attribute of the raster
as defined in the `getParameterinfo()` method.

So, we reference these arrays and upcast them (if needed) to 32-bit floating-point values, 
and then compute the outBlock containing windchill values using [this equation from NWS](http://www.nws.noaa.gov/os/windchill/index.shtml).

```Python
    def updatePixels(self, tlc, size, props, **pixelBlocks):
        ws = np.array(pixelBlocks['ws_pixels'], dtype='f4')
        t = np.array(pixelBlocks['temperature_pixels'], dtype='f4')

        ws16 = np.power(ws, 0.16)
        outBlock = 35.74 + (0.6215 * t) - (35.75 * ws16) + (0.4275 * t * ws16)
        pixelBlocks['output_pixels'] = outBlock.astype(props['pixelType'])
        return pixelBlocks
```

This method is described [here](https://github.com/Esri/raster-functions/wiki/PythonRasterFunction#updatepixels) in detail.

---------------------------------------

```Python
    def updateKeyMetadata(self, names, bandIndex, **keyMetadata):
        if bandIndex == -1:
            keyMetadata['datatype'] = 'Scientific'
            keyMetadata['datatype'] = 'Windchill'
        elif bandIndex == 0:
            keyMetadata['wavelengthmin'] = None     # reset inapplicable band-specific key metadata 
            keyMetadata['wavelengthmax'] = None
            keyMetadata['bandname'] = 'Winchill'
        return keyMetadata
```

This method is described [here](https://github.com/Esri/raster-functions/wiki/PythonRasterFunction#updatekeymetadata) in detail.
        
---------------------------------------
        
...TO BE CONTINUED.
