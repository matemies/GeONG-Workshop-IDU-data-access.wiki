
# IDMC - Internal Displacement Update (IDU) dataset
GeONG   2018  IDMC Workshop (Dataset description)


The IDU database aims to provide comprehensive information on internal displacement worldwide. It covers all countries and territories for which IDMC has obtained data on situations of internal displacement, and provides data on new displacement flows as a result of situations of:

* Internal displacement associated with conflict and generalized violence;
* Displacement associated with sudden-onset natural hazard-related disasters; and
* Displacement associated with development induce development.


![](https://user-images.githubusercontent.com/7645083/47609900-1931e180-da48-11e8-8efe-480ba683498f.PNG)
available at: [IDMC website](http://www.internal-displacement.org/)

##  Getting data

* Data end-point ( [IDU LINK ](https://backend.idmcdb.org/data/idus_view_flat?xh=csv)). 
* If error while opening the data change the extension to *.csv

##  Dataset description

The IDU dataset is a subset of the Global Internal Displacement Database [(GIDD)](http://www.internal-displacement.org/database/displacement-data) that displays new displacement flows reported in the last month.


|	Field Name	|	Description	|
|	-------------	|	-------------	|
|	id	|	ID	|
|	country	|	Country or territory name	|
|	iso3	|	ISO 3166-1 alpha-3 	|
|	centroid	|	Area approximate where the displacement event was reported	|
|	latitude	|	Latitude	|
|	longitude	|	Longitude	|
|	displacement_type	|	Type of displacement driver: Conflict, disasters or development projects	|
|	qualifier	|	Displacement figure qualifier ( how accurate is the figure)	|
|	figure	|	Total number of people displaced reported	|
|	displacement_start_date	|	Start date of displacement	|
|	displacement_end_date	|	This date describes the estimated date when displacement stoped or stope being reported, please notice that is not an indicator of IDP's reaching durable solutions.	|
|	year	|	Year of displacement 	|
|	event_name	|	Related with disasters, the local or international name of the event (e.g. Tropical Storm Haiyan)	|
|	event_start_date	|	Start date of the hazard. This date is associated with the type of hazard monitored, in the case of Hurricanes is related to the formation of the storm.	|
|	event_end_date	|	End date of the hazard evet	|
|	category	|	Hazard category (Weather related, Geophysical)	|
|	subcategory	|	displacement figure qualifier 	|
|	type	|	Hazard type according to EM-DAT	|
|	subtype	|	Hazard Sub-type according to EM-DAT	|
|	standard_popup_text	|	Text containing the description of the displacement fact and other elements. This text contains the link to the source to the original source of the displacement figure (See image below). ![Description](https://user-images.githubusercontent.com/7645083/47610270-649cbd80-da51-11e8-92d3-cf49c08a44a6.PNG)	|
|	standard_info_text	|	Short text describing the country, displacement figure and date displacement.	|

IDMC's hazard typologies are described below:

![](https://user-images.githubusercontent.com/7645083/47610027-5b105700-da4b-11e8-8200-7073e08218b3.png)
