# Project Name: Housing Costs in Texas
GitHub Repo: https://github.com/baschoff/Data-Science-Project
 
## Team Info: 

&nbsp;&nbsp;&nbsp;&nbsp;Brandon Aschoff, baschoff@angelo.edu

&nbsp;&nbsp;&nbsp;&nbsp;Louis Jensen, ljensen1@angelo.edu

&nbsp;&nbsp;&nbsp;&nbsp;Seth Eoff, seoff1@angelo.edu

## Description: 

&nbsp;&nbsp;&nbsp;&nbsp; Primary Goal: Gather data on the prices of different house sales and estimated values of houses in Texas over the last two decades. Compare the overall cost increase of houses in Texas overall to several cities in Texas. Then compare these values to Inflation values for the associated year. Alongside inflation, compare cost increase of houses to the increase in cost of raw materials. Determine if raw materials are a major contributor to housing cost increase and how they compare to inflation.

## Datasets:

1. [Zillow Home Value Index: ](https://www.kaggle.com/datasets/robikscube/zillow-home-value-index) From Kaggle, this dataset is Zillow's official Home Value Index. It is already processed and contains what Zillow calls "Zestimates." It is what they using data regression and comparison, estimate a home to be values at. It is updated monthly and has ~87 Million home Zestimates currently. This will serve as a comparison data set, we will compare the data of other sets to it. 

2. [U.S.A. Real Estate Database:](https://www.kaggle.com/datasets/ahmedshahriarsakib/usa-real-estate-dataset) From Kaggle, this dataset has much fewer houses at around 2.2 Million, but it contains far more information on the houses compared to Zillow's. We plan to use this and compare it with Zillow and potentially add some new entries into Zillow's dataset. 

3. [Consumer Price Index (CPI)](https://catalog.data.gov/dataset/consumer-price-index-cpi-ee18b) From Data.gov, this is the Consumer Price Index for 2022. It contains the prices of many different goods and services over a long period of time. Hoping it contains some data on Wood prices and other material prices. Total Size is unknown. 

4. [Commercial Real Estate Prices for United States](https://fred.stlouisfed.org/series/COMREPUSQ159N) Federal Reserve Economic Data (FRED) dataset on real estate prices. Contains Commercial Real Estate data from 2005 to 2024. The measurements are taken quarterly, so it's a relatively small data set with around 76 entries

5. [Sticky Price Consumer Price Index less Food and Energy](https://fred.stlouisfed.org/series/CORESTICKM159SFRBATL) FRED data on inflation from 1970 to 2024. Measurements are taken monthly, it contains a total 681 entries. Will compare with Kaggle Data.

6. [U.S. Inflation Database:](https://www.kaggle.com/datasets/pavankrishnanarne/us-inflation-dataset-1947-present) Kaggle data on inflation from 1947 until 2023. Measurement taken monthly with 918 entries. Will compare with FRED data.

7. [Producer Price Index by Industry: Glass and Glass Product Manufacturing](https://fred.stlouisfed.org/series/PCU3272132721) FRED Data on glass and glass products. We want this specifically for Windows prices. It contains data from 2003 to 2024. It is updated monthly and has 251 entries. 

8. [Producer Price Index by Commodity: Lumber and Wood Products](https://fred.stlouisfed.org/series/WPU08) FRED data on lumber and wood prices from 1926 until 2024. Updated monthly it has 1186 entries.

9. [Producer Price Index by Industry: Asphalt Shingle and Coating Materials Manufacturing](https://fred.stlouisfed.org/series/PCU324122324122) Fred Data on Roofing materials costs from 1975 until 2024. It is updated monthly has 587 entries.

10. [Producer Price Index by Industry: Cement and Concrete Product Manufacturing](https://fred.stlouisfed.org/series/PCU32733273) Fred data on Cement and Concrete prices from 2003 to 2024. It is updated monthly and has 251 entries. 

11. [Producer Price Index by Industry: Plumbing Fixture Fitting and Trim Manufacturing](https://fred.stlouisfed.org/series/PCU332913332913) FRED data on plumbing fixture fitting and trim manufacturing from 1947 to 2024. Updated monthly it has 934 entries. 

12. [Producer Price Index by Commodity: Metals and Metal Products: Steel Wire, Stainless Steel](https://fred.stlouisfed.org/series/WPU10170502) FRED data on stainless steel and wire costs from 2010 to 2023. It is supposed to be updated monthly and currently has 153 entries. Likely to be cut if we can't find more supporting data. 

## Details:  

1. Clean the Zillow, U.S.A. Real Estate, and Commercial Real Estate datasets

2. Create a new database containing Zillow augmented with the information in the other datasets to fill in any missing values and compare existing values. Our Goal is to get a big dataset with a lot of house prices to compare against inflation and other metrics. 

3. Clean the Sticky Price and U.S. Inflation datasets 

4. Augment Sticky Price with U.S. Inflation to compare the values for inflation over the years. Our goal is to get an estimate on inflation overall and in the housing market.

5. Clean the remaining Datasets on commodity and material prices 

6. Augment all of the commodity and material price datasets together and compare values. Our goal is a massive dataset with values for the most necessary materials for home construction 

7. Begin Visualization. Look for patterns while generating graphs to display the increase in inflation, the increase in core material costs, and the increased housing cost overall. 

8. Analyze the data during visualization for unexpected trends or potential correlations. Begin organizing the data and determine if house prices are in line with inflation or if they are moving independently of inflation

9. Finalize the visualization and data we plan to present/keep.

10. Present


