I collaboration with our colleagues, we are going to extract data for the public facing dashboards on a country basis, at the following scales:

* Admin0
* Admin1
* Admin2
* Urban areas
  * Urban areas
  * High density urban areas
* Urban fishnets (created inside the high density urban fishnets)

For all of these scales, we will attempt to attribute the following values - each country will use best available data, and will document its source; however, not all data will be available for all countries

* Comorbidity: multiply DHS results from StatCompiler (or better data when available) through WorldPop to summarize total population in each feature, and average rate.
* Population by age: summarize WorldPop demographics
* Healthcare system capacity: ???
* Mobility data: Aivin has calculated mobility statistics at the fishnet level, then Keith applied temporal statistics to generated singular metrics.
* Hotspots - this will focus on the builidng height and population density metrics developed within the World Bank

github.com/worldbank/HNP/blob/master/tables/RiskSchema.json

