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

## Inverse Distance Weighting (IDW):

Inverse Distance Weighting(IDW) is a tool used to implement an `IDW interpolation`. The tool will conduct and IDW for the `Interpolating Field` of the `Interpolation Layer` and create a raster layer first, then the tool will aggregate these values of cells (by using the mean value) and assign them to the `Input Layer` according to the spatial relationship between the cells and the `Input Layer`. This method assumes that the variable being mapped decreases in influence with distance from its sampled location.

_Learn more about the tool parameter setting of [Inverse Distance Weighting (IDW)](https://github.com/chjch/lucis_qgis/wiki/Tools#inverse-distance-weighting)._

In the following demo, we are going to interpolate the soil PH value at 0-5 cm in a research area called THLD by using the Inverse Distance Weighting (IDW) tool.

***Step 1 -Data preparation***

In this demo, we have our THLD research area (`THLD_30N`), and the point layer (`rdmpts_THLD`) containing several known soil PH value at 0-5 cm of the THLD research area.

The values stored in the `PH` column in the attribute table of the point layer (`rdmpts_THLD`) will be used as `Population Field` to do the interpolation. And the `THLD_30N` is the `Input Layer` to which the interpolated values will be assigned to.

|          Polygon Layer and Point Layer         |
|:------------------------------------------:|
|`THLD_30N` and `rdmpts_THLD`|
| ![two_layers1](images/demo2_svg1.svg) |

|          PH values contained in the  Point Layer         |
|:------------------------------------------:|
|`rdmpts_THLD`|
| ![PH_values](images/demo2_svg2.svg) |

***Step 2 -Parameter setup***

As described above, our `Input Layer` is `THLD_30N`, `Interpolation Layer` is `rdmpts_THLD`, and the `Population Field` is `PH`.

`Power Parameter` for Interpolation controls the significance of surrounding points on the interpolated value. A higher power results in less influence from distant points. It can be any real number greater than 0, but the most reasonable results will be obtained using values from 0.5 to 3. The default is 2. Here, in our example, we use the default value.

`Number of Neighbors` is an integer value specifying the number of nearest input sample points to be used to perform interpolation. The default is 12 points. Here, in our example, we use the default value.

`Search Radius` is will be used as maximum distance to find neighbors. If not provided, the function will search for all neighbors specified by Number of Neighbors. Here, we leave it as default in our example.

Then we give a name to the derived field, in our demo, we set it as `idw_PH`, and we save it to a proper location in our computer for outputting.

Finally, we click run.

|               Parameters Setting              |
|:------------------------------------------:|
| ![demo2_parameters](images/demo2_svg3.svg)|


***Step 3 -Analysis of Result***

After processing the tool, we get the result layer `my_idw`. If we open the attribute table of the layer, we can see the field `idw_PH`, this field contains the interpolated values for each polygon in our research area.

|               Output table              |             Slope percentage graph                   |
|:------------------------------------------:|:------------------------------------------:|
|![demo2_op_2](images/demo2_svg5.svg) | ![demo2_op_1](images/demo2_svg4.svg) |