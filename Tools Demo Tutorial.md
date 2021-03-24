## Zonal Statistics:

Zonal statistic is used to calculate descriptive statistics, such as mean, sum, minimum, maximum, etc., on values of a raster layer based on zones defined in another vector layer.

***Step 1 -Data preparation***

In this demo, we demonstrate how to calculate the average of slope percent in each polygon zone. Here, we prepare two layers: (a) vector layer with pre-defined polygon zones from THLD district, and (b) raster layer with values of slopes of land surface. The input vector layer defines the shape and location of the zones, and the raster layer contains the input values used in calculating the output statistic for each zone. The following images show the raster and vector layers respectively.

|          Vector layers         |    Raster layers    |
|:------------------------------------------:|:------------------------------------------:|
| ![grayscale](images/demo1_vector_data.png) | ![rgb_composite](images/demo1_raster_data.png) |


***Step 2 -Parameter setup***

After we choose the vector layer and raster layer, we can set parameters in the tool to calculate the mean slope percent in each polygon zone. Firstly, we input Vector layers and Raster layers. Then, we choose ['mean'](https://github.com/chjch/lucis_qgis/wiki/Tools#zonal-statistics) as a statistic to calculates the average of all cells in the value raster that belong to each vector zone. Then we give a name for the output column prefix called `Slp`.

![demo1_function_choose](images/demo1_parameters_setting.png)

***Step 3 -Analysis of Result***

After we processing the tools, we have a new column in output vector layer called `Slp_mean`. This column records the information about the average of slope percent according to each polygon zone. The Slope percentage graph presents symbolized result of the mean slope percent in each polygon zone. As it shows in figure, the mean slope percent in polygon zones ranges from 0 to 20.61 percentage.

|               Output table              |             Slope percentage graph                   |
|:------------------------------------------:|:------------------------------------------:|
|![demo1_result](images/demo1_table.png) | ![demo1_result_present](images/demo1_result_present.png) |

## Inverse Distance Weighting(IDW):

Inverse Distance Weighting(IDW) is a tool used to implement an `IDW interpolation`. The power parameter dictates how fast the influence to a given location by its nearby objects decays. `idw_cv`, a k-fold cross validation method is offered to determine the most appropriate value of the `power` parameter.

***Step 1 -Choose the Input layer, Interpolation layer, and Population Field***

This tool helps you to interpolate values based on the value in the field of a point layer. The output is a vector layer with interpolated values calculated based on the IDW. 

Now let's assume that we have a polygon layer (`THLD_30N`) as our research area, and a point layer (`den_diffGL`) which contains for each point the value of the difference of grazing land density between 2019 and 2010 (the field `GL1910_dif` in the point layer `den_diffGL`). 

Now we want to know the the value of the difference of grazing land density between 2019 and 2010 for each polygon in `THLD_30N` based on the knowledge of the value in the field `GL1910_dif`. So we set the Input Layer as `den_diffGL` and the Interpolation Layer as `den_diffGL`. The population field (on which the interpolation is based) is `GL1910_dif`.

|          Vector Layer and Point Layer         |    Field Contains the Value in the Point Layer   |
|:------------------------------------------:|:------------------------------------------:|
|`THLD_30N` and `den_diffGL`|`GL1910_dif`|
| ![2_layers](images/demo2_2_layers.png) | ![population_field](images/demo2_populatin_field.png) |

***Step 2 -Parameters Setting (Power Parameter for Interpolation, Number of Neighbors, and Search Radius***

Power Parameter for Interpolation controls the significance of surrounding points on the interpolated value. A higher power results in less influence from distant points. It can be any real number greater than 0, but the most reasonable results will be obtained using values from 0.5 to 3. The default is 2. Here, in our example, we use the default value.

Number of Neighbors is an integer value specifying the number of nearest input sample points to be used to perform interpolation. The default is 12 points. Here, in our example, we use the default value.

Search Radius is will be used as maximum distance to find neighbors. If not provided, the function will search for all neighbors specified by Number of Neighbors. Here, we leave it as default in our example.

Then we give a name to the derived field, in our example, we set it as `GL1910_idw`, and we save it to a proper location in our computer for outputting.

Finally, we click run.

|               Parameters Setting              |
|:------------------------------------------:|
| ![demo1_parameter_setting](images/demo2_parameters_setting.png) |


***Step 3 -Check the result***

After processing the tool, we get the result layer `MyIDW`. If we open the attribute table of the layer, we can see the field `GL1910_idw`, this field contains the interpolated value for each polygon in our research area.

|               Output Layer              |             Output Field                   |
|:------------------------------------------:|:------------------------------------------:|
|![demo2_idw_output](images/demo2_idw_output.png) | ![demo1_output_field](images/demo2_output_Field.png) |