# 1. Row Crops

## 1.1 Physical

### 1.1.1 Land Condition

### 1.1.2 Soil Condition

This model uses "Zonal Statistics" to convert raster data to vector data (with mean statistics), then runs the "Reclassify" tool to reclassify data values, and finally calculates the rating for the soil condition by using the "Weighted Sum of Fields" tool.

The weights assigned to different parameters are according to official documents, and agriculture literatures.

Note: when enter multiple field names in the "field", please separate multiple field names by  semicolon, and no space needed between different field names (e.g., Res_D_BC;Res_D_MC;Res_D_SC).

#### Input Parameters

1. InputPolygon: The research area polygon.
2. Root Zone Depth: The available root zone depth (cm) for crops.
3. Drainage: The drainage index of soil.
4. Soil (0-5 cm) PH Value: The soil PH value at the 0-5 cm soil depth.
5. Soil (5-15 cm) PH Value: The soil PH value at the 5-15 cm soil depth.
6. Soil (15-30 cm) PH Value: The soil PH value at the 15-30 cm soil depth.
7. Soil (30-60 cm) PH Value: The soil PH value at the 30-60 cm soil depth.
8. Soil (60-100 cm) PH Value: The soil PH value at the 60-100 cm soil depth.
9. Soil (100-200 cm) PH Value: The soil PH value at the 100-200 cm soil depth.
10. Weights for RZD, Drainage, and PH (different depths): The weights assigned to different parameters are according to offical documents, and agriculture literatures. The default value setting is 0.33, 0.33, 0, 0, 0, 0.089, 0.236, 0.005. These values derive from the table of the Estimated Production of Major Crops 2016 (District Medium Term Delevelopment Plan 2018-2021, pp.82), and root zone depth information for 6 major crops in the THLD (Maize, Rice, Cassava, Yam, Cocoyam, Plantain) is from different agricultural articles.

#### Reference

1. Albert, S. (2017, July 27). Plantain Organic Weed Control. Retrieved January 27, 2021, from https://harvesttotable.com/plantain-organic-weed-control/#:~:text=Root%20System%3A%20Plantain%20has%20a,depth%20of%20about%2018%20inches.
2. Grace, M. R. (1977). Cassava Processing. Rome: FAO.
3. O'SULLIVAN, J. N. (2008). Root distribution of yam (Dioscorea alata) determined by strontium tracer. Experimental Agriculture, 44(2), 223.
4. Scaling Soil Nutrient Balances: Enabling Mesolevel Applications for African Realities. (2004). Italy: Food and Agriculture Organization of the United Nations.
5. DISTRICT MEDIUM TERM DEVELOPMENT PLAN (2018-2021) “An Agenda for Jobs : Creating Prosperity And Equal Opportunity for All”. District Planning Coordinating Unit (DPCU), April. 2017.

#### Outputs

1. Soil Condition Weighted: The output shapefile for the soil condition.

## 1.2 Economic

### 1.2.1 Market

This model will firstly calculate the distance between the potential locations for marketplace (InputPolygon) and the target cities (Large city, Medium city, Small city), then rescale those distance values and set appropriate weights for different cities' sizes. 

Finally, the model will generates the "Market_Weighted" value for rating each potential marketplaces (InputPolygon) by using the weighted sum algorithm （Note: when enter multiple field names in the "field", please seperate multiple field names by  semicolon, and no space needed between different field names. e.g., Res_D_BC;Res_D_MC;Res_D_SC). The higher the value, the more suitable for the location to be the marketplace.

#### Input Parameters

1. InputPolygon: This is the polygon where the potential marketplaces might be located.

2. LargeCity: The point data that symbolizes the large cities.

3. MediumCity: The point data that symbolizes the medium cities.

4. SmallCity: The point data that symbolizes the small cities.

5. Weights by City Level: This is a weight setting for different size of cities. 

#### Outputs

1. rcrp_Market: The output shapefile for the market.

### 1.2.2 Transport Accessibility


## 1. Software and Tools

### 1.1 QGIS 3.10.8

### 1.2 QGIS Processing Algorithms

- tools
- 

## 2. Modeling Framework

- Suitability modeling for row crops
<br> <img vspace="5px" src="./images/rcrp_model_structure.png">

### 2.1 Integrated Decision Units (IDUs)

## 3. Demo
