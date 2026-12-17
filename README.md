# DataCentersVACapstone
The goal of this project is to compare data centers and water in Virginia. Specifically, how data centers that will require groundwater permits compare to drinking water permits, drought status, and groundwater management areas. 

My research question is: What impact will data centers have on available drinking water and who will be impacted? 


Datasets: 
Data on Race, Gender, and economic status were pulled from the United States Census Bureau here: *https://data.census.gov/table?g=040XX00US51,51$0500000* This data is county level data on populations of race and gender. Economic data is percent of population below the poverty level and mean income per county. I will use this data to determine who is living in counties with high counts of data centers. The formatting of this data proved quite difficult to get into a useable, county level dataset. I chose to only work with specific variables in the dataset to make it easier to clean. 
Data on Ground water withdrawls in Virginia were pulled from the 2025 Annual Water Resources report found here:*https://www.deq.virginia.gov/home/showpublisheddocument/32729/639026074417130000* Appendix 2: Geographic Distribution of Water withdrawals in 2024 MGD (Excluding power generation). This data is the average groundwater, surfacewater, and total withdrawals for each county in million gallons per day. I will use this to determine if the counties with many data centers have large withdrawal amounts. 
Data on specific waterworks level withdrawals was pulled from DEQ's Water Use Dashboard here: https://datascience.deq.virginia.gov/Water-Withdrawals-View/. This data spans 1970's to 2025 and is water level specific water withdrawals. This data will be used in comparison to the ground water withdrawals from the yearly report. I also hope to look at withdrawals over time to see if they are increasing in any of these counties. There are many NA values and many datapoints here. I selected very specific years to break this down and clean more appropriately. 
Data on data centers in VA was pulled from Piedmont Environmental Councils Existing and Proposed Data Centers - A web Map here: *https://www.pecva.org/region/loudoun/existing-and-proposed-data-centers-a-web-map/*. The data was pulled directly from Piedmont's internal list with their permission for easier data cleaning. The data can be viewed on the web map, but was downloaded from the internal list with their permission. This is a list of all proposed and built data centers in Virginia, but it is publicly sourced. I plan to use this data on the county level. 
Data on drought status will be pulled from DEQ's Daily Drought summary. *https://www.deq.virginia.gov/water/water-quantity/drought* . Currently, that data changes frequently so I plan to select when to pull the data from the archives after some additional data cleaning occurs. 
Data on Groundwater Management areas is pulled from the Commonwealth of Virginia's regulations listed here: *https://law.lis.virginia.gov/admincodefull/title9/agency25/chapter600/*. This is a list of groundwater management areas that identify the area by county and if it is the whole county or only east of Route 95. I plan to use this for mapping purposes. 

I will be comparing all of the aforementioned datasets at the locality level. This is county/city level in Virginia. Our cities are treated as counties. I will be comparing localities' data center counts and average acres to the proportion of races, genders, and income levels. I will be comparing these data center counts to the localities groundwater and surface water withdrawals, drought status, and if they are in a groundwater management area. This will show if data centers are clustering in areas with limited water resources, and if specific populations are bearing the brunt of these data centers. I plan to use all of the locality data to make maps for visual comparison as well. 

Script order: scripts 1-6 of data cleaning, i.e. 1_data_cleaning... must be run before the 1_EDA... data set. The EDA script requires the clean data sets created in the data cleaning scripts. 

All scripts contian information in line with the goal of the script and specific steps. All data has been saved in its raw form, as it was originally when pulled from websites. Only the 2025 Annual Water Resources Report and Groundwater management data had to be transformed first. The 2025 Annual Water Report was a PDF that I used adobePro to transform into a CSV file. The groundwater management data I wrote into a data frame directly from the regulations paragraph they were listed in. 


Data sets meta data: This will be updated after EDA is complete. 

Data organization will be: 
```
drinking_water_data_centers
  raw_data
    water_data_raw
    census_data_raw
    data_center_data_raw
  clean_data
     water_data_clean 
     census_data_clean
     data_center_data_clean
  scripts
    data_cleaning
    figure_creation
    analysis_writing
    map_creation
  outputs
    figures
    analysis
    maps
  archive
```
