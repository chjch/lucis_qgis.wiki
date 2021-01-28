# Tools

<img vspace="5px" src="images/QGIS_tools.png">

## Distance to Raster Cell

Calculate distance for each feature in the input data to its
nearest cell with the specified value in the raster layer. You must
make sure that the specified value is valid, i.e., it exists in the
raster layer.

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
