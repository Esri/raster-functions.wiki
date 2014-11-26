# Step-by-step: The Windchill Raster Function

In this section we explore the key steps involved in creating a simple raster function 
that relies on two rasters to compute its results.  In this example, we'll construct a 
raster that represents [wind chill](http://en.wikipedia.org/wiki/Wind_chill) using two 
rasters representing air temperature and wind-speed.
 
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

