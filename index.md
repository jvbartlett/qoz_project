# Opportunity Zones and Building Investment in Passaic County, NJ
**Jackson Bartlett** 
Command Line GIS, Fall 2026 (34:970:595)

**Opportunity Zones**

The Opportunity Zones program was created under the first Trump administration, and provides significant capital gains tax advantages for qualified investments in certain designated low-income census tracts (Qualified Opportunity Zones). This project serves as the beginning of an attempt to determine  how investors have responded to Opportunity Zone designations in New Jersey. Passaic County was chosen as a site due to its geographical diversity and its concentration of QOZs. The maps below Opportunity Zone designation with permitted building investment, land use characteristics, assessed tax value, and socio-economic indicators.

**Paterson, NJ Opportunity Zone Profile**

![Land Use and Building Investment in Paterson, NJ](Paterson_maps.png)

**Passaic, NJ Opportunity Zone Profile**

![Land Use and Building Investment in Passaic, NJ](passaic_maps.png)

**Interactive Webmap**

Passaic County, NJ, assessed values, demographic indicators, and building investment, 2016-2026.
<iframe src="passaicwebmapV3.html" height = "750" width = "1000" ></iframe>
View the interactive map [as its own page here](passaicwebmapV2_draft.html).

## Data and Methodology

**Parcel and Tax Assessment Data**

Tax records used in this project come from the [Rutgers NJ MOD IV Historical Database](https://modiv.rutgers.edu/). MOD-IV tax records from the years 2016-2025 (129,612-130,369 records) were downloaded in CSV format and joined (by gis_pin/PAMS_PIN) to 2025 parcel boundaries (132,526 polygons) for Passaic County, downloaded as a shapefile from [NJGIN Open Data](https://njogis-newjersey.opendata.arcgis.com/documents/parcels-and-mod-iv-of-passaic-county-nj-fgdb-download/about). With this method, approximately 3,750–4,500 MOD-IV records per year could not be matched directly to parcel geometries (low of 2.90% in 2018; high of 3.48% in 2016). Additionally, approximately 6,300 to 7,400 parcel geometries per year could not be matched to MOD-IV records (low of 4.75% in 2020, high of 5.57% in 2016). This data loss is only evident in maps where parcel geometries are directly used, such as the land use category maps of Passaic and Paterson.

For all other uses of parcel data, both MOD IV tax records and parcel geometries were combined by codes for each parcel's municipality and tax block code. For each tax block, assessed values were aggregatedand parcel were counted. This reduced the number of tax records to 6715-6724, and reduced the number of geometries to 6710. After joining the grouped MOD-IV records to the grouped geometries, only 49-51 grouped MOD-IV records were lost. In total, only 465-484 individual MOD-IV records were not connected to a grouped parcel geometry, accounting for less than 0.62% of net taxable value in each year. At this stage, the data could be checked for recording errors and sliver geometries. After reviewing outliers based on assessed value per square foot and checking against google maps, certain outliers were cleared, such as utility parcels which recorded millions of dollars of value on geometries only a few square feet in size, or standard suburban lots with valuations in the eight figures. All such records cleared a threshold of $1000 per square foot of land. This process affected 3-5 tax blocks per year. These records were not removed from the dataset, although their value and area measurements were cleared. Recorded acreage in MOD-IV proved unreliable, so every per-acre figure divides value by the area of the parcel polygons themselves, calculated in New Jersey State Plane feet and converted to acres. Per-acre records do not include the acreage of parcels whose values was removed.

**Building Permit Data**

Construction activity was downloaded from [the NJOIT Open Data Center](https://data.nj.gov/Reference-Data/NJ-Construction-Permit-Data/w9se-dmra/about_data), filtered to Passaic County. Cost fields were stored as text and were converted to numbers. NJOIT states that most data is automatically purged after 5 years, which would indicate that there would be little data before the middle of 2021.The dataset, however, had significant permitting records from 2019 onwards: 84 earlier records, scattered back to 1955, were dropped so that cumulative figures start cleanly in 2019. 2019, 2020, and 2021 may still be partial years for permit costs, alongside 2026, in which the last permit is dated July 29. In the years 2019-2026, one permit with unusually high costs was removed ($145,236,000 for 6 rental units and approximately 4,000 square feet). Permits were matched to blocks on municipality code and block number, then aggregated by block into cumulative construction cost and permit counts for each year. 14 permits, accounting for 0.47% of total construction costs, did not match to a block. Costs are the figures reported on the permits, rather than actual construction costs. They are recorded in nominal dollars, and are not adjusted for inflation.

**Census Data, Spatial Joins, & Opportunity Zones**

Demographic data comes from U.S. Census 5-year American Community Survey estimates from 2016-2024, which is the latest year available. Employment rates and housing occupancy rates were calculated using [Census Data Aggregator](https://pypi.org/project/census-data-aggregator/). Population density is calculated using land area estimates from Census Tiger/Line geometries.
For the interactive map, aggregated tax parcel blocks were further aggregated into census block group and tract geometries. Each tax block was assigned to the tract or block group that contains its representative point for each year. Very few blocks (in urban areas almost none) significantly crossed census block group or tract boundaries. Two blocks whose representative point fell outside every unit, by up to 43 feet, were assigned to the nearest unit. A unit's value per acre is the sum of its assigned blocks' value divided by their total parcel area (excluding blocks with cleared value columns), rather than the total acreage of the census geometry. Cumulative construction cost per acre uses total parcel area. Neither category incorporates the value of land not incorporated within parcels, such as land covered by public roads and sidewalks.
Opportunity Zones designations were downloaded as a spreadsheet from [NJ Department of Community Affairs](https://www.nj.gov/dca/dlps/home/opp_zones.shtml) and matched to 2010-2019 census tract boundaries. Tract boundaries change in 2020, but Opportunity Zone boundaries remain tied to the original boundaries of their designation.
