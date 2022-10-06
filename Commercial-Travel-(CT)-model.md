The commercial travel (CT) module simulates freight flows within the Oregon Statewide Integrated Model Version 2.x (SWIM2) modeled area, pivoting off of national freight databases and borrowed metropolitan and regional truck tour models. The CT module has been calibrated to matched observed Oregon freight patterns and flows, with an emphasis on intercity movements and interactions with external markets across North America. The CT module expands the information on _transportable_ commodity flows from the [PECAS model](https://www.hbaspecto.com/products/pecas/) embedded within the SWIM2 system. The development and implements of the CT module is described in the [SWIM v2.5 Model Development Report](https://github.com/tlumip/model-dev-report/blob/master/swim25mdr.pdf). This wiki describes how to use the CT module as currently implemented, to include interpretation of its outputs. The conceptual basis of the CT model is briefly described. The following sections cover recommended uses, input and output data, and a discussion of how trucker values of time (VOT) might be considered when using the SWIM2 models.

# Conceptual basis and history

The AA and CT modules have evolved with varying degrees of integration and consistency over the years. AA is similar in many respects to classical multi-region input-output models in formulation and the data produced, although with finer levels of spatial and temporal resolution than similar approaches such as the [TRANUS model](http://www.tranus.com/tranus-english), used in the first generation TLUMIP work, and [MEPLAN](https://www.tandfonline.com/doi/abs/10.1080/01441649008716764). From a freight modeling standpoint AA produces several useful outputs, to include production-consumption (PC) matrices by commodity and make and use coefficients. These represent state of the art inputs to commodity flow modeling even today, and have been used in one form or another throughout the evolution of the CT model.

The original CT prototype pre-dated AA and focused mostly on intercity truck flows. It fused aggregate data from the 1997 and 2003 [Commodity Flow Surveys](https://www.bts.gov/cfs) (CFS) with microdata from the 2002 [Vehicle Inventory and Use Survey](https://www.census.gov/econ/overview/se0501.html) (VIUS). When AA came online CT was overhauled to directly use the PC matrices to depict OD flows at the beta zone level and the make and use coefficients to allocate flows to specific alpha zones within the betas. Truckload equivalents (tons to trucks) were derived from the preliminary 2007 CFS data. This model validated poorly to truck counts and OD patterns gleaned from truck intercept surveys at ODOT weigh stations conducted in 1997-98 while developing the first generation statewide model in TRANUS. It was thought at the time that further calibration of AA would likely improve the results, and various ways of allocating flows to external markets to specific external stations were explored.

The later availability of the [Freight Analysis Framework](https://ops.fhwa.dot.gov/freight/freight_analysis/faf/) (FAF) was a game-changer, although early versions did not compare well with the truck intercept surveys, either. The quality of the data appeared to improve dramatically starting in V3.2, with later versions providing more robust commodity OD tonnage and value estimates by primary mode of transport and commodity. When V3.2 was released CT was updated to fuse the FAF data with PC matrices from AA, but the inconsistencies between them were so great that efforts were suspended, again assuming that further calibration of AA would resolve the inconsistencies. After experimenting with several different approaches we found that using the AA make and use coefficients to allocate the FAF flows directly to alpha zones validated the best. FAF V5.3 was used in the development of the current version of the CT module.

The CT module continues to simulate local and long-distance (inter-regional) flows separately, as shown in the flowchart below. Local truck tours typically include trips that are 50 miles or less, although some geographically isolated firms might include destinations beyond 50 miles. Similarly, trips less than 50 miles are not included in the FAF, although a very small number of trips with shorter distances are found in those data. The primary exogenous data are shown in the flowchart, which omits showing many of the calibrated inputs that users typically will not be concerned with. Prior versions of CT processed the raw FAF data "on the fly," a feature useful in model development but unnecessary in model application. The FAF flows represent static inputs to SWIM2, as it is based upon a single consensus forecast of economic growth and assumptions about changes in trade patterns over the next three decades.

<img src="https://user-images.githubusercontent.com/1524210/189215105-ff7d75fc-bbc8-4c8b-9e58-4fdd98e8a5a6.png" width=70% height=70%>

# Recommended uses

The continued dissonance between the AA and CT models calls into question how the latter might be used and interpreted. The following recommendations are offered:

+ When conducting _economic analyses_ the output from AA is probably more definitive, for it ensures consistency across the several SWIM2 models that use AA signals. The evolution of the SWIM2 simulation through time ("feed-forward") is largely driven by AA, which can impose constraints and embody assumptions for a given scenario that the static FAF is wholly insensitive to. Moreover, the growth in the Oregon economy simulated by NED and AA follows a different trajectory than the FAF low, midrange, and high FAF forecasts. A [summary of the latter](https://github.com/tlumip/swimctr/blob/a4e4ca163b66bd0d6d3d908c66dceaf3373dd757/data-raw/profile_HiLoForecasts.html), which runs from 2020 to 2050 in five-year increments, suggests they used simplistic linear growth rates rather than following trends likely to be seen in Oregon and the Pacific Northwest. 

+ Relying on the CT outputs is advised if looking at _inter-regional trade_ or _flows between Oregon and other megaregions_. AA represents external markets in a far more aggregate manner, and appears to use shadow pricing adjustments in them to tune internal (Oregon) markets. The FAF likely depicts flows to and from Oregon better by virtue of its incorporation of OD data from several freight data sources, none of which were used in AA development or application.

+ It remains an open question whether to use AA or CT data for _project or corridor analyses_. CT and FAF are completely consistent in both base and forecast years with respect to flows between FAF regions, so it is safe to consider them interchangeable at this level. Because CT based on FAF validates so much better than CT based on AA flows the former is recommended for this level of analyses. It is additionally possible to scale the CT truck value and tonnage estimates to match the AA totals for the same OD pairs to represent a range of values rather than a single estimate.

# CT inputs

The user must specify several input files and run-time properties. Unless otherwise noted the inputs are coded in comma-separated value (CSV) text format, and can optionally the compressed using [Zip](https://www.hanshq.net/zip.html), [xz](https://tukaani.org/xz/), or [gzip](https://www.gzip.org) formats. The definition of the modes of transport is a key consideration in input data coding, as they are not pre-defined in the CT module. The following freight transport modes and vehicle types are currently represented in CT:

| Mode | Description | Weight |
|:---:|---|:---:|
| SU | Single Unit | <34,000 lbs. |
| TT | SU with trailer | 34,000 - 64,000 lbs. |
| CS | Combination Semi-Tractor-Trailer | 64,000 - 80,000lbs. |
| DBL | CS with 2 trailers | 80,000 - 105,500 lbs. |
| TPT | CS with 3 trailers | >105,500 lbs. |
| SAA | Air Freight | (not assigned) |
| SRR | Rail Freight | (not assigned) |
| SWA | Marine Freight | (not assigned) |

Note that the weights shown are illustrative only, as CT is validated only by vehicle type (Mode in the table above). The five trucking modes -- SU through TPT -- are used in the FAF, and used in CT in order to maintain consistency with it. Only three types of trucks are represented in most urban and statewide truck models:

| Truck type | Mode(s) included |
|---|---|
| Light goods vehicle (LGV) | SU |
| Single-unit or medium truck | SU, TT |
| Multiple-unit or heavy truck | CS, DBL, TPT |

Note the overlap between light and medium trucks with respect to SU (single-unit) trucks. The other modes are relatively homogenous with respect to vehicle type. The SU mode, by contrast, includes everything from compact utility vans to dump trucks and tracked cranes. The former can include both private and commercial vehicles, which are not differentiated in truck counts. As a consequence, some truck models do not simulate LGV flows. The CT user will need to remember that the SU category includes all such vehicles, some of which might duplicate non-home-based trips in discretionary tours in the person travel model. 

The CT module uses data produced by the AA module and skim matrices produced by the VISUM modeling platform, as well as data unique to the CT module defined by the user. The first five files listed are produced by other SWIM components, and only require mapping to their location in a given scenario run. The remaining input files contain calibrated or synthesized inputs that the CT models either sample from or use as constraints at runtime. They typically would not be changed by the user. Their contents are described in the CT chapter of the [SWIM 2.5 Model Development Report](https://github.com/tlumip/model-dev-report/blob/master/swim25mdr.pdf).

+ `scenario_name\outputs\tXX\opautotime.zmx`: Off-peak auto travel time skim matrix for alpha zones
+ `scenario_name\outputs\tXX\opautodist.zmx`: Off-peak auto distance skim matrix for alpha zones
+ [`scenario_name\outputs\tXX\Employment.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/outputs/t19/Employment.csv): Total employment by zone and SWIM2 industry for each alpha zone
+ `scenario_name\outputs\tXX\MakeUse.csv`: The make and use coefficients by industry, created by AA earlier in the same simulation year (tXX)
+ `scenario_name\outputs\tXX\alpha2beta.csv`: Correspondence between the traffic analysis (alpha) and land use (beta) zones currently defined in the SWIM2 system
+ [`scenario_name\inputs\parameters\ct_destination_utilities.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct_destination_utilities.csv): Calibrated coefficients describing the relative weights place on density of activity at each candidate destination versus difference between interzonal distance and sampled target trip distance for any given trip. The coefficients are used to sample eligible destinations based upon the product of interzonal distance and attractions, however defined. The distances are typically limited to a certain distance (120-180 miles), beyond which are considered the realm of long-distance trips. Different weights for distance (alpha1) and attractors (alpha2) are defined for each truck type (and can be all set to unity to eliminate such scaling), otherwise known as utility parameters. In a typical gravity model formulation we divide the product of attractions and interzonal impedance by the sum of them for all zones.
+ [`scenario_name\inputs\parameters\ct_external_station_equivalencies.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct_external_station_equivalencies.csv): A table of SWIM2 external stations associated with FAF regions outside of Oregon. All flows between Oregon FAF regions and each external FAF region is assumed to flow through the external station(s) specified. The equivalencies were defined by creating shortest travel time paths from the largest city in the distal FAF region to Portland (FAF region 411) and Eugene (FAF region 419) and inspecting which SWIM2 external zone the path passed through to enter or leave Oregon.
+ [`scenario_name\inputs\parameters\ct_external_regions.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct_external_regions.csv): A table of FAF external region pairs (origins and destinations outside of the SWIM2 halo) whose flows pass through the model area (used to define through FAF flows using Oregon as a land bridge). This file was defined by examining Google Map paths between FAF regions outside of Oregon that might logically pass through the state (e.g., flows from Seattle to cities in California). 
+ [`scenario_name\inputs\parameters\ct_trip_length_targets.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct_trip_length_targets.csv): A table of observed or asserted trip distance frequency distributions by truck type is sampled to determine the desired trip length for each internal truck trip. The frequencies currently coded in this file were obtained using the trip distribution process and parameters in the FHWA [Quick Response Freight Manual II](https://trid.trb.org/view.aspx?id=859168).
+ [`scenario_name\inputs\parameters\ct_local_generation_probabilities.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct_local_generation_probabilities.csv): A table of observed or asserted trip rates by industry used to constrain the number of daily truck tours created by the model. These were originally developed using AA outputs and iteratively adjusted to match observed 2010 truck volumes in the Portland region.
+ [`scenario_name\inputs\parameters\ct_intermodal_connectors.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct_intermodal_connectors.csv): A table defining the major intermodal terminals within Oregon, which includes the Portland Airport (air freight) and the Port of Portland (marine freight) 
+ [`scenario_name\inputs\parameters\ct_sector_categories.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct_sector_categories.csv): A table that associates SWIM2 industries to the fewer industry categories used in truck tour generation. The borrowed data used to formulate and calibrate the individual CT models are mostly defined using the [North American Industry Classification System](https://www.census.gov/naics/) (NAICS) or aggregations thereof. The equivalencies in this file defines a concordance between the two systems. 
+ [`scenario_name\inputs\parameters\ct_truck_temporal_distributions.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct_truck_temporal_distributions.csv): A table of observed or asserted truck trips by tour type (local versus inter-regional) and truck type, by hour of the day. The distributions coded in this file were borrowed from Portland Metro's urban truck model in 2009 and hourly counts at selected ATR recorders in the Portland region from 2008-2011.
+ [`scenario_name\inputs\parameters\cvs_payload_weight_distributions.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/cvs_payload_weight_distributions.csv): A table of truck payload weight distributions by vehicle type compiled from the Canadian CVS and used to translate FAF flows in tons to truckload equivalents.
+ [`scenario_name\inputs\parameters\cvs_stop_pattern_frequencies.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/cvs_stop_pattern_frequencies.csv): A table of observed stop pattern frequencies for long-distance truck journeys compiled from the Canadian CVS, used to consolidate small shipments onto fewer trucks for multi-stop pick-up and delivery between their external origin and Oregon destination, or vice-versa.
+ `scenario_name\inputs\parameters\prebuild_faf_multiyear.csv.xz`: A compressed dataset that contains previously processed FAF regional flow data for several years, described in greater detail in the next section

# Updating FAF inputs

Changing the version of FAF data used in CT typically necessitates re-calibrating and re-validating the constituent models. The FAF inputs with SWIM2 are not updated as often as FHWA releases the product, especially for minor version updates. Thus, the FAF regional database used with CT can be thought of as a static input to the model. A RMarkdown script included in this repository ([`data-raw/prebuild_faf_multiyear.rmd`](https://github.com/tlumip/swimctr/blob/f94541cba199ee9d17d8baf75845a0ab7d8b22fb/data-raw/prebuild_faf_multiyear.rmd)) builds a file that contains all the FAF data, for all forecast years included in the current FAF version, in the format required by the CT module. The transformations include:

+ Dropping FAF commodity flow records that do not touch Oregon (i.e., have one or both trip ends with the SWIM2 halo or pass through Oregon)
+ Mapping external FAF regions to SWIM2 external gateways
+ Handle intermediate years between FAF forecast years (currently 2020 to 2050, in five-year increments)
+ Define flow directionality (internal, inbound, outbound, through)
+ Optionally, handle cases where the value and/or tonnage are coded as zero (values less than $1 million or less than 1000 tons, respectively)
+ The weighted distances between the origin and destination FAF regions introduced in FAF V4.x are added to FAF V5.x and later data, which only include very broad distance bands. The [script for building the weighted distances file](https://github.com/tlumip/swimctr/blob/a4e4ca163b66bd0d6d3d908c66dceaf3373dd757/data-raw/build_distance_matrix.html) is included in this repo, although the user should never need to run this script again (i.e., the weighted distances will not be updated by FHWA or third parties in the future).
+ Convert from wide format (all forecast years included on a single record for each origin, destination, commodity (`sctg2`) and mode of travel to tall format (origin, destination, commodity, and mode for each FAF base or forecast year)

The process is described in the RMarkdown script but not repeated here. The user needs to run this script only once when electing to update to a later FAF version than used to develop and validate the current CT version (currently FAF 5.3). The value of the `faf.flow.data` token, described in the next section, is updated to point to the output from the RMarkdown script, which then remains fixed (i.e., static input) until a new FAF version is processed.

# Translating FAF flows into truckload equivalents

The FAF reports commodity flows measured in annual dollars and tons for roughly 140 FAF regions across the country. The data are segmented by commodity (2-digit SCTG codes) and primary mode of transportation. Trucking is a single mode in the FAF, although some multiple mode flows use trucks for part of the journey (e.g., truck-rail, truck-air). The number of trucks used to carry the commodities are not reported. Instead, they must be imputed using exogenous assumptions and data. Both are included in the [FAF Freight Traffic Assignment](https://fafdev.ornl.gov/fafweb/data/Final%20Report_FAF4_August_2016_BP.pdf) methodology developed by Oak Ridge National Laboratory (ORNL). This process is used by FHWA to develop [maps of freight flows](https://ops.fhwa.dot.gov/freight/freight_analysis/nat_freight_stats/index.htm) between FAF regions on a national network. 

When applied in Oregon the ORNL methodology under-estimated total trucks entering and leaving the state in all directions. Moreover, a significant number of the resulting truck payload weights were inexplicably higher than measured at ODOT weigh stations, with some well beyond the legal gross vehicle weight (GVW) allowed on Oregon highways. Attempts to constrain the ORNL process to only allow payload weights within observed distributions were not successful. It was thought that re-engineering the ORNL process would require more resources than available.

A brief review of alternatives led to adaptation of prior analyses from the 2012 Canadian Commodity Flow Survey (CCFS). Unlike the U.S. version, the CCFS focuses on trucking, obtains information on the previous and next stops in addition to origin and destination, measures the GVW, and collects other vehicle attributes. This enabled the production of two summaries used by the CT module to transform commodity flows into truckload equivalents:

+ The generic trucks are allocated to the five categories defined in the ORNL method and used elsewhere in FAF processing: single-unit (SU), truck with trailer (TT), combination semi-trailer (CS), double-trailer combination (DBL), and triple-trailer combination (TPT). These allocation factors are defined by distance band, so that shorter movements are made by smaller trucks. These factors are shown in the [CVS truck allocation factors](https://github.com/tlumip/swimctr/blob/822de76f3d46f519be8e358e164cbb140f9ff3c2/data-raw/cvs_truck_allocation_factors.csv).

<img src="https://i.imgur.com/XRKLfYj.png" width = "700"/>

+ Observed distributions of payload weight by truck type are sampled to convert the total tonnage between origin and destination FAF regions into truckload equivalents. The resulting truck weights are scaled to exactly match the FAF tonnage reported for each FAF region-to-region flow. The observed distributions by truck type are shown below and stored in the [CVS payload weight distributions](https://github.com/tlumip/swimctr/blob/822de76f3d46f519be8e358e164cbb140f9ff3c2/data-raw/cvs_payload_weight_distributions.csv) file.

<img src="https://i.imgur.com/jIBnWHI.png" width = "900"/>

The process used to generate these files are contained in the [`data-raw/build_cvs_distributions.rmd`](https://github.com/tlumip/swimctr/blob/822de76f3d46f519be8e358e164cbb140f9ff3c2/data-raw/build_cvs_distributions.html) script.

# CT runtime properties

Several token-value pairs are defined in the properties file that control each SWIM2 simulation. Some are global (e.g., current simulation) year, while others are defined for each SWIM2 component. For tokens that point to files it is assumed that the value is the full folder or filename rather than relative paths, which might lead to unreliable results. Listed alphabetically, the runtime property tokens used by the CT module include:

| Property | Description |
| --- | ---|
| ct.alpha2beta | Filename for `alpha2beta.csv` |
| ct.cluster.logfile | Filename of CT cluster log file when running in parallel mode (e.g., `ct_cluster.log`) |
| ct.codePath | Path to where the CT model code resides |
| ct.cvs.payload.wt.dist | Filename for `cvs_payload_weight_distributions.csv` |
| ct.cvs.stop.pattern.freq | Filename for `cvs_stop_pattern_frequencies.csv` |
| ct.destination.utilities | Filename for `ct_destination_utilities.csv` |
| ct.distance.skims | Filename for `opautodist.zmx` |
| ct.external.gateways | Filename for `ct_external_station_equivalencies.csv` |
| ct.filePath | Path to output folder |
| ct.generation.probabilities | Filename for `ct_local_generation_probabilities.csv` |
| ct.intermodal.connectors | Filename for `ct_intermodal_connectors.csv` |
| ct.logfile | Filename for CT log file (e.g., `ct_run.log`) |
| ct.maximum.resampling.attempts | Integer value that controls the number of times tour generation sampling will repeat if it does not finish with same number of trips calculated in aggregate for the entire study area, defaults to 100 |
| ct.maximum.resampling.threshold | Floating point number defining how close the simulation must match aggregate number of trips for the entire modeled area, defaults to 1.0 |
| ct.oregon.outer.regions | Filename for `ct_external_regions.csv` |
| ct.oregon.regions | A list of FAF regions within Oregon, currently defined as 411 (Portland region) and 419 (remainder of Oregon) |
| ct.outdir | Path to scenario output folder |
| ct.properties.folder | Path to input parameters |
| ct.property | Path to the `ct.properties` file |
| ct.rcode | Location of the R script that runs the CT model (i.e., `run_ct.R`) |
| ct.sector.equivalencies | Filename for `ct_sector_categories.csv` |
| ct.synthetic.population | Filename for [`SynPop_Taz_Summary.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/SynPop_Taz_Summary.csv) |
| ct.temporal.factors | Filename for `ct_truck_temporal_distributions.csv` |
| ct.travel.time.skims | Filename for `opautotime.zmx` |
| ct.trip.length.targets | Filename for `ct_trip_length_targets.csv` |
| faf.external.scaling.factor | Asserted or estimating factor to account for FAF commodity flows grouped into single truck movement (defaults to 1.0, which assumes no such scaling) |
| faf.flow.data | Filename for `prebuilt_faf_multiyear.csv[.xz] |
| faf.truck.allocation.factors | Filename for `faf4_truck_allocation_factors.csv` |
| faf.value.deflator | A value deflator to convert FAF values from its base year to the SWIM2 model reporting year (e.g., A value of 0.938 to convert from 2012 nominal dollars to 2009 nominal dollars. The FAF forecast values are in [constant dollars based on the year of the CFS used to build the model](https://ops.fhwa.dot.gov/publications/fhwahop16043/index.htm#forecastmethodology4) (2017 in the case of FAF 5.x forecasts). |
| pecas.makeuse | Filename for `MakeUse.csv` |
| pecas.zonal.employment | Filename for `Employment.csv` |

# CT outputs

The CT module produces a single trip file, typically named `Trips_CTTruck.csv`, that combines both FAF and internal truck tour trips. The following fields are included in the output file:

| Field | Description |
|---|---|
| truckID | An identifier created within `swimctr` used for debugging purposes. The state of individual synthetic trucks can be traced through several intermediate files within a single CT run. This identifier is not persistent across different CT runs (i.e., cannot be used to compare values for a given truckID across multiple runs). |
| origin | SWIM2 alpha zone the trip originated in. |
| destination | SWIM2 alpha zone the trip was destined to. |
| tripStartTime | Trip start time expressed in 24-hour clock (HHMM) for trips originating within Oregon. A value is coded for trips originating outside of the halo, but the values are based upon observed Oregon distributions (i.e., more accurately reflects their arrival times than departure times beyond the halo). |
| tourType | String describing the geographic extent of the truck tour (inbound, internal, local, outbound, through). |
| truckType     | String denoting the truck vehicle type (currently the five categories used in the FAF: single-unit (SU), truck-trailer (TT, consisting of SU with trailer), combination semi (CS, corresponds to typical tractor-trailer configuration), double-trailer (DBL), and triple-trailer (TPT). |
| sctg2 | Two-digit [Standard Classification of Transported Goods](https://www.bts.gov/archive/publications/commodity_flow_survey/hierarchical_features) (SCTG) code of the primary cargo carried on the truck. This is derived from the FAF interregional flow database for long-distance trips. The value is derived from AA make-use coefficients for internal trips (i.e., those with both trip ends within Oregon). A value of zero signifies an empty truck. |
| value | Value in constant dollars of FAF shipments carried on each truck, deflated to the current SWIM2 base year (currently 2009) rather than the FAF year using the `faf.value.deflator` token described in the previous section. The value is unknown for internal truck tours, as tour generation estimates the number of truck trips by vehicle type. Data are not available to impute the cargo in addition to vehicle type. |
| tons | Tonnage of the FAF shipments carried on each truck. The tonnage is unknown for internal truck tours, for data on average shipment size or distributions thereof are not available for urban truck tours. |
| travel_time | The trip travel time from the VISUM skim matrix (the input `opautotime.zmx`) for this trip. Note that the travel time is only between trip ends within the SWIM2 halo. Trips with one or both trip ends outside of the halo have travel times only coded from the internal trip end to the external station (or between external stations for through trips). |
| distance | The trip distance from the VISUM skim matrix (the input `opautodist.zmx`) for this trip. The distance is between trip ends within the SWIM2 halo for truck tours. For FAF flows the distance is between its true origin and destination, even if both are outside of the SWIM2 halo. That is, the coded distance for a FAF trip from Denver to Eugene will include the entire distance between the two cities. |
| submodel | A string denoting whether this trip was derived from the FAF data (FAF) or the truck tour model for travel within the SWIM2 area (Internal). |

# Appendix: Observations on truck value of time (VOT)

The value of time (VOT) is often used in route choice and project economic appraisal calculations. The concept is relatively straightforward when considering commuters, but is significantly more complicated and difficult to interpret with respect to commercial vehicles. The VOT is tied to an average or median wage rate of the traveler, which corresponds to the driver of a commercial vehicle. There are considerable difference between reported VOT of salaried versus for-hire drivers, especially in cases where the latter are paid by the mile or number of pickups and deliveries during their shift. Moreover, the shipper's VOT may dictate both mode and route choice rather than that of the driver, especially for high-value shipments where the driver's salary is only a small portion of the value of the shipment(s) or services associated with the CV trips.

The literature abounds with studies that report driver VOT. Different methods and definitions are used to estimate the VOT, ranging from empirical derivations to stated preference surveys to econometric models. Most of the estimates presented are from North American studies published over the past two decades. Note that in most cases the VOT was pegged to a different year than publication, as shown in the Table below. Most only report values for all trucks combined, although some provided separate estimates for medium and heavy trucks.

| Category | Document              | $ year | medium | heavy | all trucks |
|----------|-----------------------|:------:|-------:|------:|-----------:|
| Study | [Halse et al 2010](https://www.toi.no/getfile.php/1314972/Publikasjoner/T%C3%98I%20rapporter/2010/1083-2010/sum-1083-2010.pdf) | 2010 |  | | 11.30 |
| Academic | [Sadabadi et al 2015](http://www.trb.org/Publications/Blurbs/171444.aspx) | 2012 | | | 22.43 |
| Academic | [Rudel 2005](https://ideas.repec.org/a/sot/journl/y2004i25-26p52-60.html) | 2000 | | | 26.84 |
| Guidance | [NYSDOT 2018](https://www.dot.ny.gov/divisions/engineering/design/dqab/hdm/hdm-repository/Recommended%20Value%20of%20Time.pdf) | 2012 | | | 29.68 |
| Guidance | [Apex 2018](https://www.th.gov.bc.ca/publications/planning/Guidelines/Business%20Case%20Guidelines/DefaultValues-BenefitCostAnalysis.pdf) | 2018 | | | 31.25 |
| Academic | [Wang & Hensher 2016](http://sydney.edu.au/business/__data/assets/pdf_file/0020/262631/ITLS-WP-16-07.pdf) | 2014 | | | 31.88 |
| Guidance | [Oregon DOT 2014](https://www.oregon.gov/ODOT/Data/Documents/The-Value-of-Travel-Time-2015.pdf) | 2013 | 24.17 | 34.22 | 32.21 |
| Academic | [Yoko et al 2014](https://www.rieti.go.jp/en/publications/rd/010.html) | 2014 | | | 33.04 |
| Guidance | HERS | 2000 | | | 33.72 |
| Academic | [Rudra 2014](https://www.sciencedirect.com/science/article/pii/S1877042814014955) | 2010 | | | 33.86 |
| Guidance | [TxDOT 2018](https://www.txdot.gov/inside-txdot/division/construction/road-user-costs.html) | 2017 | | | 33.88 |
| Guidance | [BITRE 2015](https://bitre.gov.au/publications/2015/files/is_074.pdf) | 2010 | 23.33 | 37.27 | 34.48 |
| Academic | [Toledo et al 2013](https://www.emeraldinsight.com/doi/abs/10.1108/9781781902868-012) | 2010 | | | 34.83 |
| Study    | [Miao et al 2014](https://www.sciencedirect.com/science/article/pii/S1665642314700811) | 2010 | | | 38.61 |
| Academic | [Shams 2016](http://digitalcommons.fiu.edu/cgi/viewcontent.cgi?article=4013&context=etd) | 2016 | | | 39.29 |
| Study    | [Wilbur Smith 2014](https://www.wsdot.wa.gov/sites/default/files/2012/05/04/SR520BridgeInvestmentGradeTrafficandRevenueStudyUpdate_April14.pdf) | 2010 | 34.83 | 41.80 | 40.41 |
| Academic | [Kawamura 2000](https://trrjournalonline.trb.org/doi/abs/10.3141/1725-05) | 1998 | | | 46.39 |
| Academic | [de Jong 2009](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.475.9488&rep=rep1&type=pdf) | 2002 | | | 51.01 |
| Academic | [de Jong et al 2014](https://www.sciencedirect.com/science/article/pii/S1366554514000155) | 2010 | | | 54.38 |
| Study    | [Ellis 2017](https://static.tti.tamu.edu/tti.tamu.edu/documents/TTI-2017-10.pdf) | 2016 | | | 57.01 |
| Academic | [Smalkoski & Levinson 2005](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1091828) | 2005 | | | 65.20 |
| Study    | [I-93 SEIS Appendix B 2009](https://books.google.ca/books?id=lrQ1AQAAMAAJ&pg=RA2-PA23) | 2008 | 45.89  | 90.59 | 81.65 |
| | Mean | | 32.06 | 50.97 | 39.24 |
| | Median | | 29.50 | 39.54 | 34.18 |

The values shown have been scaled to 2018 dollars using a [consumer price index (CPI) calculator](https://data.bls.gov/cgi-bin/cpicalc.pl) provided by the Bureau of Labor Statistics. The use of CPI deflators is appropriate in this case, as the values of time were expressed either wholly or mostly in terms of driver wage rates or assumed annual income levels. Data in other currencies were covered to U.S. dollars using the annual average of the corresponding year using historical [currency exchange rate data](https://xe.com/currencytables/).

The mean and median values shown ($39.24 and $34.18, respectively) appear in line with the majority of the data points. However, these values omit the value of reliability (VOR) and value of shipment (VOS). The former is considered important in route choice behavior, while the latter affects both it and economic evaluations. The VOR is typically estimated at 80-90 percent of VOT, but is not reflected in the SWIM model. The latter is attributed to long-distance travel, although approaches for how to incorporate VOS into route choice have yet to emerge. Finally, it is worth noting that context matters, as suggested by [Ellis (2017)](https://static.tti.tamu.edu/tti.tamu.edu/documents/TTI-2017-10.pdf). Drivers on tight schedules or operating in congested areas have a higher willingness to pay for tolls, suggesting that VOT might increase faster than wages over the next two decades. [Miao et al. (2014)](https://www.sciencedirect.com/science/article/pii/S1665642314700811) also found that long-distance drivers were willing to pay twice that of urban drivers for tolls. Thus, it might be appropriate to use twice the mean VOT reported above for long-distance truck travel.