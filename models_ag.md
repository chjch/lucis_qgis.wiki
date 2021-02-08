# 1. Row Crops

## Land Condition (Physical)
The tool aims to evaluate the capacity of land to respond to rain and produce useful pasture.
The assessment of land condition includes the evaluation of slope percent and land cover condition.Weight should be separated by comma.

- **Name**: `rcrp_Physical_LandCondition.model3`
- **Tools**:
  - [Reclassify Field](https://github.com/chjch/lucis_qgis/wiki/Tools#reclassify-field)
  - [Reclassify by table](https://docs.qgis.org/3.4/en/docs/user_manual/processing_algs/qgis/rasteranalysis.html#reclassify-by-table)
  - [Weight Sum of Fields](https://github.com/chjch/lucis_qgis/wiki/Tools#weighted-sum-of-fields)
  - [Zonal Statistics](https://github.com/chjch/lucis_qgis/wiki/Tools#zonal-statistics)
- **_Input parameters_**
  <ol>
  <li>Input layer: Input vector layer</li>
  <li>Land cover: Input raster layer. Land cover is usually comprised of lands with different woodland conditions and built up area.</li>
  <li>Reclassify table (for input raster): Add new value for different land cover types in table.Table is fixed as a three-column table. Column 1 represents the number of land cover types. Column 2 is the number of land cover types plus 1. Column 3 represents the value the land cover types will be given. Different columns represent different types of land cover.</li>
  </ol>
  4. Slope: Input slope raster data.
  5. Parameters for LCC: Land Capability Classification is defined as a system of grouping land into various classes based on inherent limitations imposed on sustained use by soil attributes, topography, drainage and climate. Slope percent could be attributed into 5 classes in following range<a href="#ref1"><sup>[1]</sup></a>:
        | Slope (percent rise) | Suitability |
        |----------------------|-------------|
        | 0-2                  | 9           |
        | 2-8                  | 7           |
        | 8-15                 | 5           |
        | 15-25                | 3           |
        | 25-45                | 1           |
  6. LCC Classes: Defined Classes respond to the range of Slope percent.
  7. Weight by LC Slope: Weight the suitability of land cover condition for agriculture activities and slope percent. Weight should be separated by comma.
- **Output**: `rcrp_LandCondition` (output vector layer for land condition).

## Soil Condition (Physical)

This model uses "Zonal Statistics" to convert raster data to vector data (with mean statistics), then runs the "Reclassify" tool to reclassify data values, and finally calculates the rating for the soil condition by using the "Weighted Sum of Fields" tool.

Note: when enter multiple field names in the "field", please separate multiple field names by  semicolon, and no space needed between different field names (e.g., Res_D_BC;Res_D_MC;Res_D_SC).

- **Name**: `rcrp_Physical_SoilCondition.model3`
- **Tools**:
  1. [Reclassify Field](https://github.com/chjch/lucis_qgis/wiki/Tools#reclassify-field)
  2. [Rescale Field Linearly](https://github.com/chjch/lucis_qgis/wiki/Tools#rescale-field-linearly)
  3. [Weight Sum of Fields](https://github.com/chjch/lucis_qgis/wiki/Tools#weighted-sum-of-fields)
  4. [Zonal Statistics](https://github.com/chjch/lucis_qgis/wiki/Tools#zonal-statistics)
- **_Input Parameters_**:
  1. InputPolygon: The research area polygon.
  2. Root Zone Depth: The available root zone depth (cm) for crops.
  3. Drainage: The drainage index of soil.
  4. Soil (0-5 cm) PH Value: The soil PH value at the 0-5 cm soil depth.
  5. Soil (5-15 cm) PH Value: The soil PH value at the 5-15 cm soil depth.
  6. Soil (15-30 cm) PH Value: The soil PH value at the 15-30 cm soil depth.
  7. Soil (30-60 cm) PH Value: The soil PH value at the 30-60 cm soil depth.
  8. Soil (60-100 cm) PH Value: The soil PH value at the 60-100 cm soil depth.
  9. Soil (100-200 cm) PH Value: The soil PH value at the 100-200 cm soil depth.
  10. Weights for RZD, Drainage, and PH (different depths): The weights assigned to different parameters are according to official documents, and agriculture literatures. The default value setting is 0.33, 0.33, 0, 0, 0, 0.089, 0.236, 0.005. These values derive from the table of the Estimated Production of Major Crops 2016 (District Medium Term Development Plan 2018-2021, pp.82)<a href="#ref2"><sup>[2]</sup></a>, and root zone depth information for 6 major crops in the THLD (Maize, Rice, Cassava, Yam, Cocoyam, Plantain) is from different agricultural articles<a href="#ref2"><sup>[3]</sup></a><a href="#ref2"><sup>[4]</sup></a><a href="#ref2"><sup>[5]</sup></a><a href="#ref2"><sup>[6]</sup></a>.
- **Output**: `rcrp_SoilCondition` (output vector layer for soil condition).

## Market (Economic)

This model will firstly calculate the distance between the potential locations for marketplace (InputPolygon) and the target cities (Large city, Medium city, Small city), then rescale those distance values and set appropriate weights for different cities' sizes. 

Finally, the model will generates the "Market_Weighted" value for rating each potential marketplaces (InputPolygon) by using the weighted sum algorithm （Note: when enter multiple field names in the "field", please separate multiple field names by  semicolon, and no space needed between different field names. e.g., Res_D_BC;Res_D_MC;Res_D_SC). The higher the value, the more suitable for the location to be the marketplace.

- **Name**: `rcrp_Economic_Market.model3`

- **Tools**:
  - [Distance to Point Features](https://github.com/chjch/lucis_qgis/wiki/Tools#distance-to-point-features)
  - [Rescale Field Linearly](https://github.com/chjch/lucis_qgis/wiki/Tools#rescale-field-linearly)
  - [Weight Sum of Fields](https://github.com/chjch/lucis_qgis/wiki/Tools#weighted-sum-of-fields)

- **_Input Parameters_**
  1. InputPolygon: This is the polygon where the potential marketplaces might be located.
  2. LargeCity: The point data that symbolizes the large cities.
  3. MediumCity: The point data that symbolizes the medium cities.
  4. SmallCity: The point data that symbolizes the small cities.
  5. Weights by City Level: This is a weight setting for different size of cities. 

- **Output**: `rcrp_Market` (output shapefile for the market)

## Transport Accessibility (Economic)

Transport Accessibility model are used to evaluate automobile accessibility in each parcel. The tool is able to calculate the distance to two types of roads and then weight the rescaled distances.

- **Name**: `rcrp_Economic_TransportAccessibility.model3`
- **Tools**:
  - [Distance to Line Features](https://github.com/chjch/lucis_qgis/wiki/Tools#distance-to-line-features)
  - [Reclassify Field](https://github.com/chjch/lucis_qgis/wiki/Tools#reclassify-field)
  - [Rescale Field Linearly](https://github.com/chjch/lucis_qgis/wiki/Tools#rescale-field-linearly)
  - [Weight Sum of Fields](https://github.com/chjch/lucis_qgis/wiki/Tools#weighted-sum-of-fields)

- **_Input parameters_**
  1. Input Polygon: Input vector layer
  2. Major Roads: Input vector layer.Roads with the largest capacity  usually are viewed as Major Roads.
  3. Secondary Roads: Input vector layer
  4. Weighted by Roads level: Weight value by which to multiply the fields. It can be any positive or negative decimal value. Weights should be separated by comma.(Note: the weighted fields should be separated by semicolon without space, i.e., field1;field2)

- **Outputs**: `rcrp_TransportAccessibility` (Output vector layer for Transport Accessibility)

# 2. Timber Production

# Reference

1. <a id="ref1"></a>Scopesi, C., Olivari, S., Firpo, M., Scarpellini, P., Pini, S., & Rellini, I. (2020). Land capability classification of Vernazza catchment, Cinque Terre National Park, Italy. Journal of Maps, 16(2), 357-362.
2. <a id="ref2"></a>DISTRICT MEDIUM TERM DEVELOPMENT PLAN (2018-2021) “An Agenda for Jobs : Creating Prosperity And Equal Opportunity for All”. District Planning Coordinating Unit (DPCU), April. 2017.
3. <a id="ref3"></a>Grace, M. R. (1977). Cassava Processing. Rome: FAO.
4. <a id="ref4"></a>O'SULLIVAN, J. N. (2008). Root distribution of yam (Dioscorea alata) determined by strontium tracer. Experimental Agriculture, 44(2), 223.
5. <a id="ref5"></a>Scaling Soil Nutrient Balances: Enabling Mesolevel Applications for African Realities. (2004). Italy: Food and Agriculture Organization of the United Nations.
6. <a id="ref6"></a>Albert, S. (2017, July 27). Plantain Organic Weed Control. Retrieved January 27, 2021, from https://harvesttotable.com/plantain-organic-weed-control/#:~:text=Root%20System%3A%20Plantain%20has%20a,depth%20of%20about%2018%20inches.