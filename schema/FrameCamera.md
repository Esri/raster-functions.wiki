# Frame Camera Raster Type

Frame Camera raster type allows you to manage imagery data captured by various aerial cameras, such as Icaros, UltraCam, etc. in mosaic dataset. 

In order to let ArcGIS ingest frame camera data to mosaic dataset, the user will need to convert the camera parameters and frame information into two tables – the *Frames* table and the *Cameras* table. 
For details information about what information is required, please refer to the *Frames* and *Cameras* table schema below.  

For any types of aerial cameras, not limited to the commercial large aircraft cameras listed above, even light-weighted UAVs, 
if the camera and frame information required by Esri’s *Frames* and *Cameras* table schema is provided, the imagery data can be added into mosaic dataset. 


--------

#### The *FRAMES* table

A *Frames* table contains camera information that is specific to each frame, such as frame camera image path, perspective X/Y/Z coordinate and omega/phi/kappa. 
The table defines the specification of parameters that control exterior orientation (EO) of the camera. 

Note: You can also store camera parameter values in the *Frames* table. 
And camera parameter's definition in the *Frames* table takes precedence over its definition in the *Cameras* table.

Here is the list of fields may appear in the *Frames* table:


* ##### Raster

    > `Required`. `String` or `Raster`.

    The path to the image file when `Raster` is a string field in a table or a feature class. 
    If the *Frames* table comes as a [mosaic dataset](http://resources.arcgis.com/en/help/main/10.2/index.html#//009t0000002z000000), 
    a raster catalog, or a feature class with a Raster field, it contains the managed or unmanaged raster dataset.

   
* ##### CameraID 

    > `Required`. `String`.

    The foreign key that identifies the row in the *Cameras* table that contains interior orientation parameters of the camera.
    This parameter is optional if all required fields of the *Cameras* table are defined in the *Frames* table. 
    

* ##### PrespectiveX, PrespectiveY, PrespectiveZ

    > `Required`. `Float`.

    X-, Y-, and Z-coordinates of the perspective center in ground coordinate system as defined by the `SRS` field. 


* ##### Omega, Phi, Kappa

    > `Optional`. `Float`. Units: `degrees`
    
    The rotational angle about the camera x-, y-, and z-axes.

    
* ##### Matrix

    > `Optional`. `String`.
    
    Defines the space- or semicolon-delimited set of 9 floating-point coefficients of the collinearity matrix describing points in film, image, and ground.
    The *Frames* table has to have either the `Omega`/`Phi`/`Kappa` fields or the `Matrix` field in order to completely define the exterior orientation.
    If both types of EO exist in the table, the transformation matrix value will be used. 

    
* ##### Shape

    > `Optional`. `Geometry`.
    
    A polygon identifying the region containing valid image data which would then define the footprint of the corresponding mosaic dataset item. 
    It defaults to the extents of the raster transformed to map coordinates. 


* ##### Name

    > `Optional`. `String`.
    
    Friendly name identifying the image. The parameter defaults to the base file name of the image.


* ##### Tag

    > `Optional`. `String`.
    
    This field is used in raster function template processing. Tag usually defines which type of raster the image is, for example, MS for multi-spectral, Pan for panchromatic. 


* ##### GroupName

    > `Optional`. `String`.
    
    This field is used for raster function template with grouping option. All images with the same group name participate together in a function processing.


* ##### StripName

    > `Optional`. `String`.
    
    Frame camera data may provide information on which flight string (run) the image belongs to. This field define the name of the strip (run).






--------
    
#### The *CAMERAS* table


Each row in the *Cameras* table describes a camera--by defining interior orientation parameters like focal length, principle point, and the transformation between image- and film-space.

Note: we expect the values for the parameters based on a couple of rules 
1.	The origin of the film coordinate is at the center of the film
Here is the list of fields may appear in the *Cameras* table.


* ##### CameraID

    > `Required`. `String`.

    This is primary key field uniquely identifies a cammera. It neeeds to match the value of the `CameraID` field in the *Frames* table.


* ##### FocalLength

    > `Required`. `Float`. Units: `microns`

    Focal length of the camera.


* ##### PrincipalX, PrincipalY

    > `Optional`. `Float`. Units: `microns`

    X- and Y-coordinates of offset of the principal point of autocollimation.


* ##### A0, A1, A2, B0, B1, B2

    > `Required`. `Float`.

    Coefficient of the affine transformation that establishes a relationship between image-space and film-space. The direction of this transformation is indicated using the `AffineDirection` field. 
    If `AffineDirection` field does not exist, default is image-space to film-space.

    A0 represents the translation in x direction. 
    A1 represents the change of scale in x direction.
    A1 = mx * cos t, where mx is the change of scale in x direction. t is the rotation angle, measured counterclockwise from the x-axis. 
    A2 represents the skewing of the x direction. 
    A2 = my * (k * cos t –  sin t), where k is the shear factor along the x-axis = tan (skew angle) (the skew angle is measured from the y-axis)
    B0 represents the translation in y direction. 
    B1 represents the change of scale in y direction.
    B1 = my * cos t, where my is the change of scale in y direction. t is the rotation angle, measured counterclockwise from the x-axis.
    B2 represents the skewing of the x direction. 
    B2 = my * (k * sin t + cos t), where k is the shear factor along the x-axis = tan (skew angle) (the skew angle is measured from the y-axis)


* ##### BlockName

    > `Optional`. `String`.

    Name of the block (project) to which this image belongs.


* ##### NRows, NCols

    > `Optional`. `Integer`.

    Number of rows and columns of pixels in the image.


* ##### NBands

    > `Optional`. `Integer`.

    Number of bands in the image.


* ##### PixelType

    > `Optional`. `String` or `Integer`.

    The pixel type of the image described as numeric value matching rstPixelType. Give either the string or the number, for example, 8_BIT_UNSIGNED or 3.
    Numeric value domain: 
    {PT_U1 = 0, PT_U2 = 1, PT_U4 = 2, PT_UCHAR = 3, PT_CHAR = 4, PT_USHORT = 5, PT_SHORT = 6, PT_ULONG = 7, PT_LONG = 8, PT_FLOAT = 9, PT_DOUBLE = 10, PT_COMPLEX = 11, PT_DCOMPLEX = 12, PT_CSHORT = 13, PT_CLONG = 14}
    String value domain:
    {8_BIT_UNSIGNED, 8_BIT_SIGNED, 16_BIT_UNSIGNED, 16_BIT_SIGNED, 32_BIT_UNSIGNED, 32_BIT_SIGNED, 32_BIT_FLOAT, 1_BIT, 2_BIT, 4_BIT, 64_BIT}


* ##### SRS

    > `Optional`. `String` or `Numeric`.

    Coordinate system associated with the perspective point as WKT-PRJ string or file path or EPSG code. Defaults to data-specified or mosaic dataset SR.


* ##### AffineDirection

    > `Optional`. `Integer`.

    Specifies the direction in which the IO affine transformation is indicated. If unspecified, a default direction of image-to-film (+1) is assumed.
    Value domain: {+1:image-to-film; -1:film-to-image}



* ##### OrientationType

    > `Optional`. `String`. Default: `OPK`

    Specifies how the rotational EO parameters are described. 
    Value domain:
    OPK - Indicates that rotational EO parameters are defined as angles in {Omega, Phi, Kappa, AngleDirection} fields.
    RPY - Indicates that rotational EO parameters are defined as angles in {Roll, Pitch, Yaw, AngleDirection} fields.
    Matrix - Indicates that rotational EO parameters are defined as a matrix of nine coefficients in the 'Matrix' field.


* ##### AverageZ

    > `Optional`. `Float`.

    The average ground height. Defaults to value specified in raster type's orthorectification properties or zero if unspecified.


* ##### ApplyECC

    > `Optional`. `Boolean`. Default: `1: Yes`

    Indicates whether to account for earth curvature when apply transformations with respect to ground coordinates. 
    Value domain: {0: No; 1: Yes}.


* ##### EarthRadius	

    > `Optional`. `Float`. Units: `meters`. Default: `6378137.0`

    Alternative value for use in earth curvature adjustment. 


* ##### AngleDirection

    > `Optional`. `Integer`. Default: `-1: clockwise`

    Specifies the direction in which the EO angles are indicated. 
    If unspecified, all angles are assumed to be indicated in the clockwise direction with respect to their corresponding axes (AngleDirection = -1). 	
    Value domain: {+1: counter-clockwise; -1: clockwise}	


* ##### Polarity

    > `Optional`. `Integer`. Default: `-1: opposite side`

    Indicates whether the image-plane is presumed to be on the same or the opposite side of the perspective center as the (object-) ground-plane. Assumes opposite side by default (Polarity = -1).	
    Value domain: {+1: same side; -1: opposite side}	


* ##### DistortionType

    > `Optional`. `String`. Default: `Konrady`

    Specifies how the lens distortion is described.
    Konrady - Indicates that the third and fifth powers of the radial distances are applied on the Konrady coefficients towards deriving the final correction for radial distortion. Also, indicates that the lens distortion is defined using the five coefficients in the Konrady field. 
    Radial - Indicates that distortion is defined as a set of (r,v) pairs indicating radial distance and corresponding distortion value.


* ##### Konrady

    > `Optional`. `String`. Units: `mm`

    Specifies the set of five space- or semicolon-delimited Konrady coefficients describing radial distortion, for example, 0;0;0;0;0	
    ![Radial distortion](https://github.com/Esri/raster-functions/wiki/images/FrameCamera_RadialDistortion_Konrady.png) 


* ##### RadialDistances

    > `Optional`. `String`. Units: `microns`

    Space- or semicolon-delimited radial distances indicated as an ordered set of N values <r[i]>. Each r[i] distance value has a corresponding d[i] distortion value.


* ##### RadialDistortions

    > `Optional`. `String`. Units: `microns`

    Space- or semicolon-delimited distortion values indicated as an ordered set of N values <d[i]>. Each d[i] distortion value corresponds to the distance value r[i].

