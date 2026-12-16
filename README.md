# DataCentersVACapstone
The goal of this project is to compare data centers and water in Virginia. Specifically, how data centers that will require groundwater permits compare to drinking water permits, drought status, and groundwater management areas. 

My research question is: What impact will data centers have on available drinking water and who will be impacted? 


Datasets: 
Data on Race, Gender, and economic status were pulled from the United States Census Bureau here: *https://data.census.gov/table?g=040XX00US51,51$0500000*
Data on Ground water withdrawls in Virginia were pulled from the 2025 Annual Water Resources report found here:*https://www.deq.virginia.gov/home/showpublisheddocument/32729/639026074417130000* Appendix 2: Geographic Distribution of Water withdrawals in 2024 MGD (Excluding power generation)
Data on specific waterworks level withdrawals was pulled from 
Data on data centers in VA was pulled from Piedmont Environmental Councils Existing and Proposed Data Centers - A web Map here: *https://www.pecva.org/region/loudoun/existing-and-proposed-data-centers-a-web-map/*. The data was pulled directly from Piedmont's internal list with their permission for easier data cleaning. 
Data on crought status will be npulled from DEQ's Daily Drought summary. *https://www.deq.virginia.gov/water/water-quantity/drought*
Data on Groundwater Management areas is pulled from the Commonwealth of Virginia's regulations listed here: *https://law.lis.virginia.gov/admincodefull/title9/agency25/chapter600/*


Data sets meta data: 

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
