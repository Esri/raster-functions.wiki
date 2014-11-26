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
Unless you plan to house multiple raster function in this one module, I'd recommend that your class name match your module name.

Next, we define the special [__init__() method](https://docs.python.org/2/reference/datamodel.html#object.__init__) that will allows 
us customize our function object (a specific instance of our Windchill class) as soon as it's created.

Here we are setting the `name` and `description` attributes of the object using the 
[self variable](https://freepythontips.wordpress.com/2013/08/07/the-self-variable-in-python-explained) 
that represents the newly created instance.  

These two attributes of a python raster function object are recognized by ArcGIS as 
short and long descriptors of our raster function. 

---------------------------------------

Now, we define a function that describes what our raster function needs from the user or any component that interacts with our function. 
The details of this function are described [here](https://github.com/Esri/raster-functions/wiki/PythonRasterFunction#getparameterinfo).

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

The details of this function are described [here](https://github.com/Esri/raster-functions/wiki/PythonRasterFunction#getconfiguration).


...TO BE CONTINUED.
