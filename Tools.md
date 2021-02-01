# Tools

<img vspace="5px" src="images/QGIS_tools.png">

## Density of Line Features

Calculate density of line features within the specified search radius of each input polygon features.
        
### Input Layer
Input vector layer.

### Line Layer
Input line layer.

### Cell Size for Rasterizing Line Features
The size of cells, to which the line features are rasterized.

### Search Radius
The search radius created around the polygons to calculate the density. The default set is 0, which means the calculating area is the area of each polygon feature. Units need to be specified.

### Areal Unint
The desired area units of the output density values.

### Output Column Name
Name of the column storing distances in the output layer.

### Output
Output vector layer.

## Density of Point Features

Calculate density of point features within the specified search radius of each input polygon features.

### Input Layer
Input vector layer.
### Point Layer
Input point layer.
### Population Field
Field denoting population values for each point. Thepopulation field is the count or quantity to be used in thecalculation of a continuous surface.
### Search Radius
The search radius created around the polygons tocalculate the density. The default set is 0, which means thecalculating area is the area of each polygonfeature. Units need to be specified.
### Areal Unint
The desired area units of the output density values.
### Output Column Name
Name of the column storing distances in the outputlayer.
### Output
Output vector layer.

## Distance to Line Features

Calculate distance for each feature in the input data to its nearest neighbor in the line layer.

### Input Layer
Input vector layer.
### Line Layer
Input line layer.
### Cell Size for Rasterizing Line Features
The size of cells, to which the line features arerasterized.
### Distance Method
Choose between
[Euclidean Distance](https://www.wikiwand.com/enEuclidean_distance) or
[Manhattan Distance](https://www.wikiwand.com/enTaxicab_geometry).
### Output Data Type
Choose between _integer_ or _float_(default) output value.
### Output Column Name
Name of the column storing distances in the outputlayer.
### Output
Output vector layer.

## Distance to Point Features

Calculate distance for each feature in the input data to its nearest neighbor in the point dataset.

### Input Layer
Input vector layer.
### Point Layer
Input point layer.
### Distance Method
Choose between
Choose between
[Euclidean Distance](https://www.wikiwand.com/enEuclidean_distance) or
[Manhattan Distance](https://www.wikiwand.com/enTaxicab_geometry).
### Output Data Type
Choose between _integer_ or _float_(default) output value.
### Output Column Name
Name of the column storing distances in the outputlayer.
### Output
Output vector layer.

## Distance to Raster Cell

Calculate distance for each feature in the input data to its
nearest cell with the specified value in the raster layer. You must make sure that the specified value is valid, i.e., it exists in the raster layer.

### Input

Input vector layer.

### Raster

Input raster layer.

### Cell Value

The value of cells, to which distances are calculated.

### No Data

Value should be considered as "no data" in the raster layer.

### Distance Method

Choose between
[Euclidean Distance](https://www.wikiwand.com/en/Euclidean_distance) or
[Manhattan Distance](https://www.wikiwand.com/en/Taxicab_geometry).

### Output Data Format

Choose between _integer_ or _float_ (default) output value.

### Output Column Name

Name of the column storing distances in the output layer.

### Output

Output vector layer

## Erase

Erase the part in input layer that overlaps with the erase layer.
        
### Input Layer
Input vector layer.
### Erase Layer
The features to be used to erase coincident featuresin the input.
### Output
Output vector layer.

## Inverse Distance Weighting

This function implements an `IDW interpolation`. The power parameter dictates how fast the influence to a given locationby its nearby objects decays. `idw_cv`, a k-foldcross validation method is offered to determine themost appropriate value of the `power` parameter.

### Input Layer
Input vector layer, to which will be assigned theinterpolated value.
### Interpolation Layer
The input features containing the values to beinterpolated.
### Power Parameter for Interpolation
The exponent of distance.
Controls the significance of surrounding points onthe interpolated value. A higher power results in less influence fromdistant points. It can be any real number greater than 0, but the most reasonableresults will be obtained using values from 0.5 to 3. The default is 2.
### Number of Neighbors
An integer value specifying the number of nearestinput sample points to be used to perform interpolation. The default is 12points.
### Search Radius
Maximum distance used to find neighbors. If notprovided, the function will search for all neighbors specified by Number ofNeighbors.
### Output Data Type
Choose between _integer_ or _float_ (default) output value.
### Output Field Name
Name of the column storing distances in the outputlayer.
### Output Layer
Output vector layer.