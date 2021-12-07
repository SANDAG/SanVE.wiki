The table below contains brief descriptions of the output files from the SDRSPM. 

### Output Files Contents

- <a href="#module_1">1. Household Modules – VESimHouseholds package</a>
- <a href="#module_2">2. Land Use Modules – VELandUse package</a>
- <a href="#module_3">3. Transport Supply Modules – VETransportSupply package</a>
- <a href="#module_4">4. Household Vehilce Modules – VEHouseholdVehicles package</a>
- <a href="#module_5">5. Household Travel Modules – VEHouseholdTravel package</a>
- <a href="#module_6">6. Powertrain and Fuel Modules – VEPowertrainsAndFuels package</a>
- <a href="#module_7">7. Travel Performance – VETravelPerformance package</a>
- <a href="#module_8">8. Heavy Vehicle Emissions – VETravelPerformance*</a>

<table>
	<tbody>
		<tr>
			<th>NAME</th>
			<th>TYPE</th>
			<th>UNITS</th>
			<th>DESCRIPTION</th>
			<th>TABLE</th>
			<th>GROUP</th>
		</tr>
		<tr>
			<td colspan="6"><a id='module_1'>1. Household Modules. - VESimHouseholds package</a></td>
		</tr>
		<tr>
			<td colspan="6">1.1 Create Households</td>
		</tr>
		<tr>
			<td>NumHh</td>
			<td>households</td>
			<td>Household</td>
			<td>Number of households (non-group quarters)</td>
			<td>Azone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>NumGq</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of people in non-institutional group quarters</td>
			<td>Azone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HhId</td>
			<td>character</td>
			<td>ID</td>
			<td>Unique household ID</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Azone</td>
			<td>character</td>
			<td>ID</td>
			<td>Azone ID</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Marea</td>
			<td>character</td>
			<td>ID</td>
			<td>Marea ID</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HhSize</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of persons</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Age0to14</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Persons in 0 to 14 year old age group</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Age15to19</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Persons in 15 to 19 year old age group</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Age20to29</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Persons in 20 to 29 year old age group</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Age30to54</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Persons in 30 to 54 year old age group</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Age55to64</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Persons in 55 to 64 year old age group</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Age65Plus</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Persons in 65 or older age group</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HhType</td>
			<td>character</td>
			<td>category</td>
			<td>Coded household age composition (e.g. 2-1-0-2-0-0) or Grp for group quarters</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">1.2 Predict Workers</td>
		</tr>
		<tr>
			<td>Wkr15to19</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Workers in 15 to 19 year old age group</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Wkr20to29</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Workers in 20 to 29 year old age group</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Wkr30to54</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Workers in 30 to 54 year old age group</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Wkr55to64</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Workers in 55 to 64 year old age group</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Wkr65Plus</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Workers in 65 or older age group</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Workers</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Total workers</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>NumWkr</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of workers residing in the zone</td>
			<td>Azone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">1.3 Assign Life Cycle</td>
		</tr>
		<tr>
			<td>LifeCycle</td>
			<td>character</td>
			<td>category</td>
			<td>Household life cycle as defined by 2009 NHTS LIF_CYC variable</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">1.4 Predict Income</td>
		</tr>
		<tr>
			<td>Income</td>
			<td>currency</td>
			<td>USD.1999</td>
			<td>Total annual household (non-qroup &amp; group quarters) income</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6"><a id='module_2'>2. Land Use Modules - VELandUse package</a></td>
		</tr>
		<tr>
			<td colspan="6">2.1 PredictHousing Module</td>
		</tr>
		<tr>
			<td>HouseType</td>
			<td>character</td>
			<td>category</td>
			<td>Type of dwelling unit in which the household resides (SF = single family, MF = multi-family, GQ = group quarters</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Bzone</td>
			<td>character</td>
			<td>ID</td>
			<td>ID of Bzone in which household resides</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>SF</td>
			<td>integer</td>
			<td>DU</td>
			<td>Number of households living in single family dwelling units in zone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>MF</td>
			<td>integer</td>
			<td>DU</td>
			<td>Number of households living in multi-family dwelling units in zone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>GQ</td>
			<td>integer</td>
			<td>DU</td>
			<td>Number of persons living in group quarters in zone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Pop</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Population residing in zone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>NumHh</td>
			<td>households</td>
			<td>Household</td>
			<td>Number of households (non-group and group quarters) residing in zone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>NumWkr</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of workers residing in zone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">2.2 Locate Employment</td>
		</tr>
		<tr>
			<td>TotEmp</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Total number of jobs in zone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>RetEmp</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of jobs in retail sector in zone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>SvcEmp</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of jobs in service sector in zone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HhId</td>
			<td>character</td>
			<td>ID</td>
			<td>Unique household ID</td>
			<td>Worker</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>WkrId</td>
			<td>character</td>
			<td>ID</td>
			<td>Unique worker ID</td>
			<td>Worker</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Bzone</td>
			<td>character</td>
			<td>ID</td>
			<td>Bzone ID of worker job location</td>
			<td>Worker</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Azone</td>
			<td>character</td>
			<td>ID</td>
			<td>Azone ID of worker job location</td>
			<td>Worker</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Marea</td>
			<td>character</td>
			<td>ID</td>
			<td>Marea ID of worker job location</td>
			<td>Worker</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>DistanceToWork</td>
			<td>distance</td>
			<td>MI</td>
			<td>Distance from home to work assuming location at Bzone centroid and 'Manhattan' distance</td>
			<td>Worker</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">2.3 AssignLocTypes</td>
		</tr>
		<tr>
			<td>LocType</td>
			<td>character</td>
			<td>category</td>
			<td>Location type (Urban, Town, Rural) of the place where the household resides</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Marea</td>
			<td>character</td>
			<td>ID</td>
			<td>Name of metropolitan area (Marea) that household is in or NA if none</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>UrbanPop</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Urbanized area population in the Bzone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TownPop</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Town (i.e. urban but non-urbanized area) population in the Bzone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>RuralPop</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Rural (i.e. non-urbanized area) population in the Bzone</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>UrbanPop</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Urbanized area population in the Marea (metropolitan area)</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TownPop</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Town (i.e. urban but non-urbanized area) in the Marea</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>RuralPop</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Rural (i.e. non-urbanized area) population in the Marea (metropolitan area)</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>UrbanIncome</td>
			<td>currency</td>
			<td>USD.2010</td>
			<td>Total household income of the urbanized area population in the Marea (metropolitan area)</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TownIncome</td>
			<td>currency</td>
			<td>USD.2010</td>
			<td>Total household income of the town (i.e. urban but non-urbanized area) population in the Marea</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>RuralIncome</td>
			<td>currency</td>
			<td>USD.2010</td>
			<td>Total household income of the rural (i.e. non-urbanized area) population in the Marea (metropolitan area)</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">2.4 Calculate4DMeasures</td>
		</tr>
		<tr>
			<td>D1B</td>
			<td>compound</td>
			<td>PRSN/ACRE</td>
			<td>Gross population density (people/acre) on unprotected (i.e. developable) land in zone (Ref: EPA 2010 Smart Location Database)</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>D1C</td>
			<td>compound</td>
			<td>JOB/ACRE</td>
			<td>Gross employment density (jobs/acre) on unprotected land (i.e. developable) land in zone (Ref: EPA 2010 Smart Location Database)</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>D1D</td>
			<td>compound</td>
			<td>HHJOB/ACRE</td>
			<td>Gross activity density (employment + households) on unprotected land in zone (Ref: EPA 2010 Smart Location Database)</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>D2A_JPHH</td>
			<td>compound</td>
			<td>JOB/HH</td>
			<td>Ratio of jobs to households in zone (Ref: EPA 2010 Smart Location Database)</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>D2A_WRKEMP</td>
			<td>compound</td>
			<td>PRSN/JOB</td>
			<td>Ratio of workers to jobs in zone (Ref: EPA 2010 Smart Location Database)</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>D2A_EPHHM</td>
			<td>double</td>
			<td>employment &amp; household entropy</td>
			<td>Employment and household entropy measure for zone considering numbers of households, retail jobs, service jobs, and other jobs (Ref: EPA 2010 Smart Location Database)</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>D5</td>
			<td>double</td>
			<td>NA</td>
			<td>Destination accessibility of zone calculated as harmonic mean of jobs within 2 miles and population within 5 miles</td>
			<td>Bzone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">2.5 CalculateUrbanMixMeasure</td>
		</tr>
		<tr>
			<td>IsUrbanMixNbrhd</td>
			<td>integer</td>
			<td>binary</td>
			<td>Flag identifying whether household is (1) or is not (0) in urban mixed-use neighborhood</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">2.6 AssignParkingRestrictions</td>
		</tr>
		<tr>
			<td>FreeParkingSpaces</td>
			<td>integer</td>
			<td>parking spaces</td>
			<td>Number of free parking spaces available to the household</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ParkingUnitCost</td>
			<td>currency</td>
			<td>USD</td>
			<td>Daily cost for long-term parking (e.g. paid on monthly basis)</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>OtherParkingCost</td>
			<td>currency</td>
			<td>USD</td>
			<td>Daily cost for parking at shopping locations or other locations of paid parking not including work (not adjusted for number of vehicle trips)</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>PaysForParking</td>
			<td>integer</td>
			<td>binary</td>
			<td>Does worker pay for parking: 1 = yes, 0 = no</td>
			<td>Worker</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>IsCashOut</td>
			<td>integer</td>
			<td>binary</td>
			<td>Is worker paid parking in cash-out-buy-back program: 1 = yes, 0 = no</td>
			<td>Worker</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ParkingCost</td>
			<td>currency</td>
			<td>USD</td>
			<td>Daily cost for long-term parking (e.g. paid on monthly basis)</td>
			<td>Worker</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">2.7 AssignDemandManagement</td>
		</tr>
		<tr>
			<td>IsIMP</td>
			<td>integer</td>
			<td>binary</td>
			<td>Identifies whether household is participant in travel demand management individualized marketing program (IMP): 1 = yes, 0 = no</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>PropTdmDvmtReduction</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional reduction in household DVMT due to participation in travel demand management programs</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>IsECO</td>
			<td>integer</td>
			<td>binary</td>
			<td>Identifies whether worker is a participant in travel demand management employee commute options program: 1 = yes, 0 = no</td>
			<td>Worker</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">2.8 Assign Car Service Availability</td>
		</tr>
		<tr>
			<td>CarSvcLevel</td>
			<td>character</td>
			<td>category</td>
			<td>Level of car service availability. High means access is competitive with household owned car. Low is not competitive.</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6"><a id='module_3'>3. Transport Supply Modules – VETransportSupply package</a></td>
		</tr>
		<tr>
			<td colspan="6">3.1 AssignTransitService</td>
		</tr>
		<tr>
			<td>TranRevMiPC</td>
			<td>compound</td>
			<td>MI/PRSN/YR</td>
			<td>Ratio of annual bus-equivalent revenue-miles (i.e. revenue-miles at the same productivity - passenger miles per revenue mile - as standard bus) to urbanized area population</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>VanDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Total daily miles traveled by vans of various sizes to provide demand responsive, vanpool, and similar services.</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>BusDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Total daily miles traveled by buses of various sizes to provide bus service of various types.</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>RailDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Total daily miles traveled by light rail, heavy rail, commuter rail, and similar types of vehicles.</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">3.2 AssignRoadMiles</td>
		</tr>
		<tr>
			<td>FwyLaneMiPC</td>
			<td>compound</td>
			<td>MI/PRSN</td>
			<td>Ratio of urbanized area freeway and expressway lane-miles to urbanized area population</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6"><a id='module_4'>4. Household Vehilce Modules – VEHouseholdVehicles package</a></td>
		</tr>
		<tr>
			<td colspan="6">4.1 AssignDrivers</td>
		</tr>
		<tr>
			<td>Drv15to19</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of drivers 15 to 19 years old</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Drv20to29</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of drivers 20 to 29 years old</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Drv30to54</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of drivers 30 to 54 years old</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Drv55to64</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of drivers 55 to 64 years old</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Drv65Plus</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of drivers 65 or older</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Drivers</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of drivers in household</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>DrvAgePersons</td>
			<td>people</td>
			<td>PRSN</td>
			<td>Number of people 15 year old or older in the household</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">4.2 AssignVehicleOwnership</td>
		</tr>
		<tr>
			<td>Vehicles</td>
			<td>vehicles</td>
			<td>VEH</td>
			<td>Number of automobiles and light trucks owned or leased by the household including high level car service vehicles available to driving-age persons</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">4.3 Assign Vehicle Type</td>
		</tr>
		<tr>
			<td>NumLtTrk</td>
			<td>vehicles</td>
			<td>VEH</td>
			<td>Number of light trucks (pickup, sport-utility vehicle, and van) owned or leased by household</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>NumAuto</td>
			<td>vehicles</td>
			<td>VEH</td>
			<td>Number of automobiles (i.e. 4-tire passenger vehicles that are not light trucks) owned or leased by household</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">4.4 Create Vehicle Table</td>
		</tr>
		<tr>
			<td>HhId</td>
			<td>character</td>
			<td>ID</td>
			<td>Unique household ID</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>VehId</td>
			<td>character</td>
			<td>ID</td>
			<td>Unique vehicle ID</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Azone</td>
			<td>character</td>
			<td>ID</td>
			<td>Azone ID</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Marea</td>
			<td>character</td>
			<td>ID</td>
			<td>Marea ID</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>VehicleAccess</td>
			<td>character</td>
			<td>category</td>
			<td>Identifier whether vehicle is owned by household (Own), if vehicle is low level car service (LowCarSvc), or if vehicle is high level car service (HighCarSvc)</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Type</td>
			<td>character</td>
			<td>category</td>
			<td>Vehicle body type: Auto = automobile, LtTrk = light trucks (i.e. pickup, SUV, Van)</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">4.5 Assign Vehicle Age</td>
		</tr>
		<tr>
			<td>Age</td>
			<td>time</td>
			<td>YR</td>
			<td>Vehicle age in years</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">4.6 Calculate Vehicle Ownership Cost</td>
		</tr>
		<tr>
			<td>OwnCost</td>
			<td>currency</td>
			<td>USD.2017</td>
			<td>Annual cost of vehicle ownership including depreciation, financing, insurance, taxes, and residential parking in dollars</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>OwnCostPerMile</td>
			<td>currency</td>
			<td>USD.2017</td>
			<td>Annual cost of vehicle ownership per mile of vehicle travel (dollars per mile)</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>InsCost</td>
			<td>currency</td>
			<td>USD.2017</td>
			<td>Annual vehicle insurance cost in dollars</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HasPaydIns</td>
			<td>integer</td>
			<td>binary</td>
			<td>Identifies whether household has pay-as-you-drive insurance for vehicles: 1 = Yes, 0 = no</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">4.7 Adjust Vehicle Ownership</td>
		</tr>
		<tr>
			<td>Age</td>
			<td>time</td>
			<td>YR</td>
			<td>Vehicle age in years</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>VehicleAccess</td>
			<td>character</td>
			<td>category</td>
			<td>Identifier whether vehicle is owned by household (Own), if vehicle is low level car service (LowCarSvc), or if vehicle is high level car service (HighCarSvc)</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>OwnCost</td>
			<td>currency</td>
			<td>USD</td>
			<td>Annual cost of vehicle ownership including depreciation, financing, insurance, taxes, and residential parking in dollars</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>OwnCostPerMile</td>
			<td>currency</td>
			<td>USD</td>
			<td>Annual cost of vehicle ownership per mile of vehicle travel (dollars per mile)</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>InsCost</td>
			<td>currency</td>
			<td>USD</td>
			<td>Annual vehicle insurance cost in dollars</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>SwitchToCarSvc</td>
			<td>integer</td>
			<td>binary</td>
			<td>Identifies whether a vehicle was switched from owned to car service</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>OwnCostSavings</td>
			<td>currency</td>
			<td>USD</td>
			<td>Annual vehicle ownership cost (depreciation, finance, insurance, taxes) savings in dollars resulting from substituting the use of car services for a household vehicle</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>OwnCost</td>
			<td>currency</td>
			<td>USD</td>
			<td>Annual household vehicle ownership cost (depreciation, finance, insurance, taxes) savings in dollars</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>Vehicles</td>
			<td>vehicles</td>
			<td>VEH</td>
			<td>Number of automobiles and light trucks owned or leased by the household including high level car service vehicles available to driving-age persons</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>NumLtTrk</td>
			<td>vehicles</td>
			<td>VEH</td>
			<td>Number of light trucks (pickup, sport-utility vehicle, and van) owned or leased by household</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>NumAuto</td>
			<td>vehicles</td>
			<td>VEH</td>
			<td>Number of automobiles (i.e. 4-tire passenger vehicles that are not light trucks) owned or leased by household</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>NumHighCarSvc</td>
			<td>vehicles</td>
			<td>VEH</td>
			<td>Number of high level service car service vehicles available to the household (difference between number of vehicles owned by the household and number of driving age persons for households having availability of high level car services</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6"><a id='module_5'>5. Household Travel Modules – VEHouseholdTravel package</a></td>
		</tr>
		<tr>
			<td colspan="6">5.1 Calculate Household Daily Vehicle Miles Traveled</td>
		</tr>
		<tr>
			<td>Dvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Average daily vehicle miles traveled by the household in autos or light trucks</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>UrbanHhDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Average daily vehicle miles traveled in autos or light trucks by households residing in the urbanized portion of the Marea</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TownHhDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Average daily vehicle miles traveled in autos or light trucks by households residing in town (urban but not urbanized) portion of the Marea</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>RuralHhDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Average daily vehicle miles traveled in autos or light trucks by households residing in the rural (non-urban) portion of the Marea</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">5.2 Calculate Non-Automobile or 'Alternative' Mode Trips</td>
		</tr>
		<tr>
			<td>WalkTrips</td>
			<td>compound</td>
			<td>TRIP/YR</td>
			<td>Average number of walk trips per year by household members</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>BikeTrips</td>
			<td>compound</td>
			<td>TRIP/YR</td>
			<td>Average number of bicycle trips per year by household members</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TransitTrips</td>
			<td>compound</td>
			<td>TRIP/YR</td>
			<td>Average number of public transit trips per year by household members</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">5.3 Calculate Vehicle Trips</td>
		</tr>
		<tr>
			<td>VehicleTrips</td>
			<td>compound</td>
			<td>TRIP/DAY</td>
			<td>Average number of vehicle trips per day by household members</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>AveVehTripLen</td>
			<td>distance</td>
			<td>MI</td>
			<td>Average household vehicle trip length in miles</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">5.4 Divert Single-occupant Vehicle Travel</td>
		</tr>
		<tr>
			<td>PropDvmtDiverted</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of household DVMT diverted to bicycling, electric bikes, or other 'low-speed' travel modes</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>AveTrpLenDiverted</td>
			<td>distance</td>
			<td>MI</td>
			<td>Average length in miles of vehicle trips diverted to bicycling, electric bikes, or other 'low-speed' travel modes</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>SovDvmtProp</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of household DVMT in single-occupant vehicle trips</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6"><a id='module_6'>6. Powertrain and Fuel Modules – VEPowertrainsAndFuels package</a></td>
		</tr>
		<tr>
			<td colspan="6">6.1 Calculate Carbon Intensity</td>
		</tr>
		<tr>
			<td>ElectricityCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Carbon intensity of electricity at point of consumption (grams CO2e per megajoule)</td>
			<td>Azone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HhAutoFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by household automobiles (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HhLtTrkFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by household light trucks (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>CarSvcAutoFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by car service automobiles (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>CarSvcLtTrkFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by car service light trucks (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcAutoFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by commercial service automobiles (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcLtTrkFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by commercial service light trucks (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by heavy trucks (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TransitVanFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuel used by transit vans (grams CO2e per megajoule)</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TransitBusFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuel used by transit buses (grams CO2e per megajoule)</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TransitRailFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuel used by transit rail vehicles (grams CO2e per megajoule)</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">6.2 Assign Household Vehicle Powertrains</td>
		</tr>
		<tr>
			<td>ElectricityCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Carbon intensity of electricity at point of consumption (grams CO2e per megajoule)</td>
			<td>Azone</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HhAutoFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by household automobiles (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HhLtTrkFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by household light trucks (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>CarSvcAutoFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by car service automobiles (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>CarSvcLtTrkFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by car service light trucks (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcAutoFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by commercial service automobiles (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcLtTrkFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by commercial service light trucks (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuels used by heavy trucks (grams CO2e per megajoule)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TransitVanFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuel used by transit vans (grams CO2e per megajoule)</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TransitBusFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuel used by transit buses (grams CO2e per megajoule)</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TransitRailFuelCI</td>
			<td>compound</td>
			<td>GM/MJ</td>
			<td>Average carbon intensity of fuel used by transit rail vehicles (grams CO2e per megajoule)</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6"><a id='module_7'>7. Travel Performance – VETravelPerformance package</a></td>
		</tr>
		<tr>
			<td colspan="6">7.1 Calculate Road VMT</td>
		</tr>
		<tr>
			<td>HvyTrkDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Average daily vehicle miles of travel on roadways in the region by heavy trucks during the base year. The value for this input may be NA instead of number. In that case, if a state abbreviation is provided, the base year value is calculated from the state per capita rate tabulated by the LoadDefaultRoadDvmtValues.R script and the base year population. If the state abbreviation is NA (as for a metropolitan model) the base year value is calculated from metropolitan area per capita rates and metropolitan area population.</td>
			<td>Region</td>
			<td>Global</td>
		</tr>
		<tr>
			<td>UrbanLdvDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Average daily vehicle miles of travel on roadways in the urbanized portion of the Marea by light-duty vehicles during the base year. This value may be omitted if a value for UzaNameLookup is provided so that a value may be computed from the urbanized area per capita rate tabulated by the LoadDefaultRoadDvmtValues.R script and the base year urban population.</td>
			<td>Marea</td>
			<td>Global</td>
		</tr>
		<tr>
			<td>UrbanHvyTrkDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Average daily vehicle miles of travel on roadways in the urbanized portion of the Marea by heavy trucks during he base year. This value may be omitted if a value for UzaNameLookup is provided so that a value may be computed from the urbanized area per capita rate tabulated by the LoadDefaultRoadDvmtValues.R script and the base year urban population.</td>
			<td>Marea</td>
			<td>Global</td>
		</tr>
		<tr>
			<td>HvyTrkDvmtIncomeFactor</td>
			<td>compound</td>
			<td>MI/USD</td>
			<td>Ratio of Region base year heavy truck DVMT to household income</td>
			<td>Region</td>
			<td>Global</td>
		</tr>
		<tr>
			<td>HvyTrkDvmtPopulationFactor</td>
			<td>compound</td>
			<td>MI/PRSN</td>
			<td>Ratio of Region base year heavy truck DVMT to population</td>
			<td>Region</td>
			<td>Global</td>
		</tr>
		<tr>
			<td>HvyTrkUrbanDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Region heavy truck daily vehicle miles of travel in urbanized areas</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkNonUrbanDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Region heavy truck daily vehicle miles of travel outside of urbanized areas (i.e. in town or rural areas)</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcDvmtHhDvmtFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Ratio of Marea base year commercial service DVMT to household DVMT</td>
			<td>Marea</td>
			<td>Global</td>
		</tr>
		<tr>
			<td>ComSvcDvmtIncomeFactor</td>
			<td>compound</td>
			<td>MI/USD</td>
			<td>Ratio of base year commercial service vehicle DVMT to household income</td>
			<td>Marea</td>
			<td>Global</td>
		</tr>
		<tr>
			<td>HvyTrkDvmtIncomeFactor</td>
			<td>compound</td>
			<td>MI/USD</td>
			<td>Ratio of base year heavy truck DVMT to household income</td>
			<td>Marea</td>
			<td>Global</td>
		</tr>
		<tr>
			<td><h5>ComSvcDvmtPopulationFactor</h5></td>
			<td>compound</td>
			<td>MI/PRSN</td>
			<td>Ratio of base year commercial service vehicle DVMT to population</td>
			<td>Marea</td>
			<td>Global</td>
		</tr>
		<tr>
			<td>HvyTrkDvmtPopulationFactor</td>
			<td>compound</td>
			<td>MI/PRSN</td>
			<td>Ratio of base year heavy truck DVMT to population</td>
			<td>Marea</td>
			<td>Global</td>
		</tr>
		<tr>
			<td>LdvUrbanRoadProp</td>
			<td>double</td>
			<td>proportion</td>
			<td>The proportion of the DVMT of households residing in the marea and associated commercial service DVMT that occurs on urbanized area roadways in the marea</td>
			<td>Marea</td>
			<td>Global</td>
		</tr>
		<tr>
			<td>ComSvcUrbanDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Commercial service daily vehicle miles of travel associated with Marea urbanized household activity</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcTownDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Commercial service daily vehicle miles of travel associated with Marea town household activity</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcRuralDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Commercial service daily vehicle miles of travel associated with Marea rural household activity</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkUrbanDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Heavy truck daily vehicle miles of travel on urbanized area roadways in the Marea</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdvFwyArtDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Light-duty daily vehicle miles of travel in the urbanized portion of the Marea occurring on freeway or arterial roadways</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdvOthDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Light-duty daily vehicle miles of travel in the urbanized portion of the Marea occurring on other roadways</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkFwyDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Heavy truck daily vehicle miles of travel in the urbanized portion of the Marea occurring on freeways</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkArtDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Heavy truck daily vehicle miles of travel in the urbanized portion of the Marea occurring on arterial roadways</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkOthDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Heavy truck daily vehicle miles of travel in the urbanized portion of the Marea occurring on other roadways</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>BusFwyDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Bus daily vehicle miles of travel in the urbanized portion of the Marea occurring on freeways</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>BusArtDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Bus daily vehicle miles of travel in the urbanized portion of the Marea occurring on arterial roadways</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>BusOthDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Bus daily vehicle miles of travel in the urbanized portion of the Marea occuring on other roadways</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>UrbanHhPropUrbanDvmt</td>
			<td>double</td>
			<td>proportion</td>
			<td>Average proportion of urban household DVMT traveled on urban roads in the marea where the household resides</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>NonUrbanHhPropUrbanDvmt</td>
			<td>double</td>
			<td>proportion</td>
			<td>Average proportion of non-urban household DVMT traveled on urban roads in the marea where the household resides</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>UrbanDvmtProp</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of household DVMT traveled on urban roads in the marea where the household resides</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">7.2 Calculate Road Performance</td>
		</tr>
		<tr>
			<td>LdvFwyDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Light-duty daily vehicle miles of travel in the urbanized portion of the Marea occurring on freeways</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdvArtDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Light-duty daily vehicle miles of travel in the urbanized portion of the Marea occurring on arterial roadways</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdvAveSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average speed (miles per hour) of light-duty vehicle travel on urban area roads</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkAveSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average speed (miles per hour) of heavy truck travel on urban area roads</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>BusAveSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average speed (miles per hour) of bus travel on urban area roads</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>NonUrbanAveSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average speed (miles per hour) of vehicle travel on non-urban area roads</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdvTotDelay</td>
			<td>time</td>
			<td>HR</td>
			<td>Total light-duty vehicle delay (hours per day) on urban area roads</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkTotDelay</td>
			<td>time</td>
			<td>HR</td>
			<td>Total heavy truck vehicle delay (hours per day) on urban area roads</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>BusTotDelay</td>
			<td>time</td>
			<td>HR</td>
			<td>Total bus vehicle delay (hours per day) on urban area roads</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>AveCongPrice</td>
			<td>currency</td>
			<td>USD</td>
			<td>Average price paid (dollars per mile) in congestion fees</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>FwyDvmtPropNoneCong</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of freeway DVMT occurring when there is no congestion</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>FwyDvmtPropModCong</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of freeway DVMT occurring when congestion is moderate</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>FwyDvmtPropHvyCong</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of freeway DVMT occurring when congestion is heavy</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>FwyDvmtPropSevCong</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of freeway DVMT occurring when congestion is severe</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>FwyDvmtPropExtCong</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of freeway DVMT occurring when congestion is extreme</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ArtDvmtPropNoneCong</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of arterial DVMT occurring when there is no congestion</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ArtDvmtPropModCong</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of arterial DVMT occurring when congestion is moderate</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ArtDvmtPropHvyCong</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of arterial DVMT occurring when congestion is heavy</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ArtDvmtPropSevCong</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of arterial DVMT occurring when congestion is severe</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ArtDvmtPropExtCong</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of arterial DVMT occurring when congestion is extreme</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>FwyNoneCongSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average freeway speed (miles per hour) when there is no congestion</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>FwyModCongSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average freeway speed (miles per hour) when congestion is moderate</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>FwyHvyCongSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average freeway speed (miles per hour) when congestion is heavy</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>FwySevCongSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average freeway speed (miles per hour) when congestion is severe</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>FwyExtCongSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average freeway speed (miles per hour) when congestion is extreme</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ArtNoneCongSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average arterial speed (miles per hour) when there is no congestion</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ArtModCongSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average arterial speed (miles per hour) when congestion is moderate</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ArtHvyCongSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average arterial speed (miles per hour) when congestion is heavy</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ArtSevCongSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average arterial speed (miles per hour) when congestion is severe</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ArtExtCongSpeed</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average arterial speed (miles per hour) when congestion is extreme</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>OthSpd</td>
			<td>compound</td>
			<td>MI/HR</td>
			<td>Average speed (miles per hour) on other roadways</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LambdaAdj</td>
			<td>double</td>
			<td>constant</td>
			<td>Constant to adjust the modeled lambda parameter to match base year freeway and arterial LDV proportions</td>
			<td>Marea</td>
			<td>Global</td>
		</tr>
		<tr>
			<td colspan="6">7.3 Calculate Fuel and Electric Energy Economy</td>
		</tr>
		<tr>
			<td>LdvSpdSmoothFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of light-duty internal combustion engine (ICE) vehicle MPG due to speed smoothing</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkSpdSmoothFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of heavy truck internal combustion engine (ICE) vehicle MPG due to speed smoothing</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>BusSpdSmoothFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of bus internal combustion engine (ICE) vehicle MPG due to speed smoothing</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdvEcoDriveFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of light-duty internal combustion engine (ICE) vehicle MPG due to eco-driving</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkEcoDriveFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of heavy truck internal combustion engine (ICE) vehicle MPG due to eco-driving</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>BusEcoDriveFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of bus internal combustion engine (ICE) vehicle MPG due to eco-driving</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdIceFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of light-duty internal combustion engine (ICE) vehicle MPG due to congestion</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdHevFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of light-duty hybrid-electric vehicle (HEV) MPG due to congestion</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdEvFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of light-duty battery electric vehicle (EV) MPkWh due to congestion</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdFcvFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of light-duty fuel cell vehicle (FCV) MPkWh due to congestion</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HdIceFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of heavy-duty internal combustion engine (ICE) vehicle MPG due to congestion</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdvEcoDriveFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of light-duty internal combustion engine (ICE) vehicle MPG due to eco-driving in uncongested conditions</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkEcoDriveFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of heavy truck internal combustion engine (ICE) vehicle MPG due to eco-driving in uncongested conditions</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>BusEcoDriveFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of bus internal combustion engine (ICE) vehicle MPG due to eco-driving in uncongested conditions</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdIceFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of light-duty internal combustion engine (ICE) vehicle MPG in uncongested conditions</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdHevFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of light-duty hybrid-electric vehicle (HEV) MPG in uncongested conditions</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdEvFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of light-duty battery electric vehicle (EV) MPkWh in uncongested conditions</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>LdFcvFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of light-duty fuel cell vehicle (FCV) MPkWh in uncongested conditions</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HdIceFactor</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportional adjustment of heavy-duty internal combustion engine (ICE) vehicle MPG in uncongested conditions</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">7.4 Adjust Fuel and Electric Energy Economy</td>
		</tr>
		<tr>
			<td>MPG</td>
			<td>compound</td>
			<td>MI/GGE</td>
			<td>Average miles of vehicle travel powered by fuel per gasoline equivalent gallon</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>GPM</td>
			<td>compound</td>
			<td>GGE/MI</td>
			<td>Average gasoline equivalent gallons per mile of vehicle travel powered by fuel</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>MPKWH</td>
			<td>compound</td>
			<td>MI/KWH</td>
			<td>Average miles of vehicle travel powered by electricity per kilowatt-hour</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>KWHPM</td>
			<td>compound</td>
			<td>KWH/MI</td>
			<td>Average kilowatt-hours per mile of vehicle travel powered by electricity</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>MPGe</td>
			<td>compound</td>
			<td>MI/GGE</td>
			<td>Average miles of vehicle travel per gasoline equivalent gallon (fuel and electric powered)</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ElecDvmtProp</td>
			<td>double</td>
			<td>proportion</td>
			<td>Average miles of vehicle travel per gasoline equivalent gallon (fuel and electric powered)</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>FuelCO2ePM</td>
			<td>compound</td>
			<td>GM/MI</td>
			<td>Average grams of carbon-dioxide equivalents produced per mile of travel powered by fuel</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ElecCO2ePM</td>
			<td>compound</td>
			<td>GM/MI</td>
			<td>Average grams of carbon-dioxide equivalents produced per mile of travel powered by electricity</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>IsEcoDrive</td>
			<td>integer</td>
			<td>binary</td>
			<td>Flag identifying whether drivers in household are eco-drivers</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">7.5 Calculate Vehicle Operating Cost</td>
		</tr>
		<tr>
			<td>AveVehCostPM</td>
			<td>currency</td>
			<td>USD.2010</td>
			<td>Average out-of-pocket cost in dollars per mile of vehicle travel</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>AveSocEnvCostPM</td>
			<td>currency</td>
			<td>USD.2010</td>
			<td>Average cost in dollars of the social and environmental impacts per mile of vehicle travel</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>AveRoadUseTaxPM</td>
			<td>currency</td>
			<td>USD.2010</td>
			<td>Average road use taxes in dollars collected per mile of vehicle travel</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>DvmtProp</td>
			<td>double</td>
			<td>proportion</td>
			<td>Proportion of household DVMT allocated to vehicle</td>
			<td>Vehicle</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>AveGPM</td>
			<td>compound</td>
			<td>GGE/MI</td>
			<td>Average gasoline equivalent gallons per mile of household vehicle travel</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>AveKWHPM</td>
			<td>compound</td>
			<td>KWH/MI</td>
			<td>Average kilowatt-hours per mile of household vehicle travel</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>AveCO2ePM</td>
			<td>compound</td>
			<td>GM/MI</td>
			<td>Average grams of carbon-dioxide equivalents produced per mile of household vehicle travel</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">7.6 Adjust DVMT Based on Budget</td>
		</tr>
		<tr>
			<td>Dvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Average daily vehicle miles traveled by the household in autos or light trucks</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>UrbanHhDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Average daily vehicle miles traveled in autos or light trucks by households residing in urban locations of the Marea</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>RuralHhDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Average daily vehicle miles traveled in autos or light trucks by households residing in rural locations of the Marea</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TownHhDvmt</td>
			<td>compound</td>
			<td>MI/DAY</td>
			<td>Average daily vehicle miles traveled in autos or light trucks by households residing in town locations of the Marea</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>DailyGGE</td>
			<td>compound</td>
			<td>GGE/DAY</td>
			<td>Gasoline equivalent gallons consumed per day by household vehicle travel</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>DailyKWH</td>
			<td>compound</td>
			<td>KWH/DAY</td>
			<td>Kilowatt-hours consumed per day by household vehicle travel</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>DailyCO2e</td>
			<td>compound</td>
			<td>GM/DAY</td>
			<td>Grams of carbon-dioxide equivalents produced per day by household vehicle travel</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>WalkTrips</td>
			<td>compound</td>
			<td>TRIP/YR</td>
			<td>Average number of walk trips per year by household members</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>BikeTrips</td>
			<td>compound</td>
			<td>TRIP/YR</td>
			<td>Average number of bicycle trips per year by household members</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>TransitTrips</td>
			<td>compound</td>
			<td>TRIP/YR</td>
			<td>Average number of public transit trips per year by household members</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>VehicleTrips</td>
			<td>compound</td>
			<td>TRIP/DAY</td>
			<td>Average number of vehicle trips per day by household members</td>
			<td>Household</td>
			<td>Year</td>
		</tr>
		<tr>
			<td colspan="6">7.7 Calculate Commercial Vehicles Emissions</td>
		</tr>
		<tr>
			<td>ComSvcUrbanGGE</td>
			<td>compound</td>
			<td>GGE/DAY</td>
			<td>Average daily amount of hydrocarbon fuels consumed by commercial service vehicles associated with urban household activity in gas gallon equivalents</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcNonUrbanGGE</td>
			<td>compound</td>
			<td>GGE/DAY</td>
			<td>Average daily amount of hydrocarbon fuels consumed by commercial service vehicles associated with rural and town household activity in gas gallon equivalents</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkUrbanGGE</td>
			<td>compound</td>
			<td>GGE/DAY</td>
			<td>Average daily amount of hydrocarbon fuels consumed by heavy trucks on urbanized area roadways in the Marea in gas gallon equivalents</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcUrbanKWH</td>
			<td>compound</td>
			<td>KWH/DAY</td>
			<td>Average daily amount of electricity consumed by commercial service vehicles associated with urban household activity in kilowatt-hours</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcNonUrbanKWH</td>
			<td>compound</td>
			<td>KWH/DAY</td>
			<td>Average daily amount of electricity consumed by commercial service vehicles associated with rural and town household activity in kilowatt-hours</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkUrbanKWH</td>
			<td>compound</td>
			<td>KWH/DAY</td>
			<td>Average daily amount of electricity consumed by heavy trucks on urbanized area roadways in the Marea in kilowatt-hours</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcUrbanCO2e</td>
			<td>compound</td>
			<td>GM/DAY</td>
			<td>Average daily amount of carbon-dioxide equivalents produced by commercial service vehicles associated with urban household activity in grams</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>ComSvcNonUrbanCO2e</td>
			<td>compound</td>
			<td>GM/DAY</td>
			<td>Average daily amount of carbon-dioxide equivalents produced by commercial service vehicles associated with rural and town household activity in grams</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkUrbanCO2e</td>
			<td>compound</td>
			<td>GM/DAY</td>
			<td>Average daily amount of carbon-dioxide equivalents produced by heavy trucks on urbanized area roadways in the Marea in grams</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td><h5>ComSvcAveUrbanAutoCO2eRate</h5></td>
			<td>compound</td>
			<td>GM/MI</td>
			<td>Average amount of carbon-dioxide equivalents produced by commercial service automobiles per mile of travel on urbanized area roadways in grams per mile</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td><h5>ComSvcAveUrbanLtTrkCO2eRate</h5></td>
			<td>compound</td>
			<td>GM/MI</td>
			<td>Average amount of carbon-dioxide equivalents produced by commercial service light trucks per mile of travel on urbanized area roadways in grams per mile</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkAveUrbanCO2eRate</td>
			<td>compound</td>
			<td>GM/MI</td>
			<td>Average amount of carbon-dioxide equivalents produced by heavy trucks per mile of travel on urbanized area roadways in grams per mile</td>
			<td>Marea</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkNonUrbanGGE</td>
			<td>compound</td>
			<td>GGE/DAY</td>
			<td>Average daily amount of hydrocarbon fuels consumed by heavy trucks on rural and town roadways in the Region in gas gallon equivalents</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkUrbanGGE</td>
			<td>compound</td>
			<td>GGE/DAY</td>
			<td>Average daily amount of hydrocarbon fuels consumed by heavy trucks on urbanized area roadways in the Region in gas gallon equivalents</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkNonUrbanKWH</td>
			<td>compound</td>
			<td>KWH/DAY</td>
			<td>Average daily amount of electricity consumed by heavy trucks on rural and town roadways in the Region in kilowatt-hours</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkUrbanKWH</td>
			<td>compound</td>
			<td>KWH/DAY</td>
			<td>Average daily amount of electricity consumed by heavy trucks on urbanized area roadways in the Region in kilowatt-hours</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkNonUrbanCO2e</td>
			<td>compound</td>
			<td>GM/DAY</td>
			<td>Average daily amount of carbon-dioxide equivalents produced by heavy trucks on rural and town roadways in the Region in grams</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
		<tr>
			<td>HvyTrkUrbanCO2e</td>
			<td>compound</td>
			<td>GM/DAY</td>
			<td>Average daily amount of carbon-dioxide equivalents produced by heavy trucks on urbanized area roadways in the Region in grams</td>
			<td>Region</td>
			<td>Year</td>
		</tr>
	</tbody>
</table>

<a href="#top">Go To Top</a>