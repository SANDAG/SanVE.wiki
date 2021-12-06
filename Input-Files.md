The following table contains brief descriptions of the input files required to execute the SDRSPM. Click on the file names for details on all variables within each input file. Navigate to Input Files Data Dictionary to browse through all input files and their respective attribute details. Detailed information can be found [here]()*.

### Input Files Contents

- <a href="#azone">Azone</a>
- <a href="#bzone">Bzone</a>
- <a href="#marea">Marea</a>
- <a href="#region">Region</a>

<table>
	<tbody>
		<tr>
			<td>
				<p>File Name</p>
			</td>
			<td>
				<p>Purpose</p>
			</td>
			<td>
				<p>File Type</p>
			</td>
			<td>
				<p>Prepared By</p>
			</td>
		</tr>
		<tr>
			<td colspan="5">
				<p><a id="azone"><strong>Azone</strong></a></p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_carsvc_characteristics.csv</a></p>
			</td>
			<td>
				<p>This file specifies the different characteristics for high and low car service level and is used in the CreateVehicleTable and AssignVehicleAge modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG</p>
				<p>Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_charging_availability.csv</a></p>
			</td>
			<td>
				<p>This file has data on proportion of different household types who has EV charging available and is used in the AssignHHVehiclePowertrain module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>VE Default</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_fuel_power_cost.csv</a></p>
			</td>
			<td>
				<p>This file supplies data for retail cost of fuel and electricity and is used in the CalculateVehicleOperatingCost module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG</p>
				<p>Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_gq_pop_by_age.csv</a></p>
			</td>
			<td>
				<p>This file contains group quarters population estimates/forecasts by age and is used in the CreateHouseholds module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG</p>
				<p>Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href=""><a href="">azone_hhsize_targets.csv</a></p>
			</td>
			<td>
				<p>This file contains the household specific targets and is used in CreateHouseholds module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG</p>
				<p>Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_hh_ave_veh_per_driver.csv</a></p>
			</td>
			<td>
				<p>This file contains&nbsp;the average number of household vehicles per licensed driver by&nbsp;Azone&nbsp;and is used in AssignVehilceOwnership module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG</p>
				<p>Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_hh_lttrk_prop.csv</a></p>
			</td>
			<td>
				<p>This file specifies the light truck proportion of the vehicle fleet and is used in&nbsp;AssignVehicleType&nbsp;module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_hh_pop_by_age.csv</a></p>
			</td>
			<td>
				<p>This file contains population estimates/forecasts by age and is used in the CreateHouseholds module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_hh_veh_mean_age.csv</a></p>
			</td>
			<td>
				<p>This file provides inputs for mean auto age and mean light truck age and is used in the AssignVehicleAge module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_hh_veh_own_taxes.csv</a></p>
			</td>
			<td>
				<p>This file provides inputs for flat fees/taxes (i.e.&nbsp;annual cost per vehicle) and ad valorem taxes (i.e.&nbsp;percentage of vehicle value paid in taxes). The file is used in CalculateVehicleOwnCost module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>VE Default</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_payd_insurance_prop.csv</a></p>
			</td>
			<td>
				<p>This file provides inputs on the proportion of households having PAYD (pay-as-you-drive) insurance and is used in the CalculateVehicleOwnCost module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>VE Default</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_per_cap_inc.csv</a></p>
			</td>
			<td>
				<p>This file contains information on regional average per capita household and group quarters income in year 2010 dollars and is used in the PredictIncome module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_prop_sov_dvmt_diverted.csv</a></p>
			</td>
			<td>
				<p>This file provides inputs for a goal for diverting a portion of SOV travel within a 20-mile tour distance and is used in the DivertSovTravel module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_relative_employment.csv</a></p>
			</td>
			<td>
				<p>These optional input values specify by age group,&nbsp;Azone, and year the proportions of persons in the age group and&nbsp;Azone&nbsp;who are workers relative to the proportions in the model estimation year.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_vehicle_access_times.csv</a></p>
			</td>
			<td>
				<p>This file supplies data for vehicle access and egress time and is used in the CalculateVehicleOperatingCost module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">azone_veh_use_taxes.csv</a></p>
			</td>
			<td>
				<p>This file supplies data for vehicle related taxes and is used in the CalculateVehicleOperatingCost module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td colspan="5">
				<p><a id="bzone"><strong>Bzone</strong></a></p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_carsvc_availability.csv</a></p>
			</td>
			<td>
				<p>This file contains the information about level of car service availability and is used in the AssignCarSvcAvailability module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_dwelling_units.csv</a></p>
			</td>
			<td>
				<p>This file contains the number single-family, multi-family and group-quarter dwelling units and is used in the PredictHousing module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_employment.csv</a></p>
			</td>
			<td>
				<p>This file contains the total, retail and service employment by zone and is used in the LocateEmployment module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_hh_inc_qrtl_prop.csv</a></p>
			</td>
			<td>
				<p>This file contains the proportion of households in 1st, 2nd, 3rd, and 4th quartile of household income and is used in the PredictHousing module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_lat_lon.csv</a></p>
			</td>
			<td>
				<p>This file contains the latitude and longitude of the centroid of the zone and is used in the LocateEmployment module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_network_design.csv</a></p>
			</td>
			<td>
				<p>This file contains the intersection density in terms of pedestrian-oriented intersections having four or more legs per square mile and is used in the Calculate4DMeasures module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_parking.csv</a></p>
			</td>
			<td>
				<p>This file contains the parking information and is used in the AssignParkingRestrictions module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_transit_service.csv</a></p>
			</td>
			<td>
				<p>This file supplies the data on relative public transit accessibility and is used in the AssignTransitService module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_travel_demand_mgt.csv</a></p>
			</td>
			<td>
				<p>This file contains the information about workers and households participating in demand management programs and is used in the AssignDemandManagement module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>VE Default</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_unprotected_area.csv</a></p>
			</td>
			<td>
				<p>This file contains the information about unprotected (i.e., developable) area within the zone and is used in the Calculate4DMeasures module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_urban-mixed-use_prop.csv</a></p>
			</td>
			<td>
				<p>This file contains the target proportion of households located in mixed-used neighborhoods in zone and is used in the CalculateUrbanMixMeasure module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">bzone_urban-town_du_proportions.csv</a></p>
			</td>
			<td>
				<p>This file contains proportion of Single-Family, Multi-Family and Group Quarter dwelling units within the urban portion of the zone and is used in the AssignLocTypes module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td colspan="5">
				<p><a id="marea"><strong>Marea</strong></a></p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">marea_base_year_dvmt.csv</a></p>
			</td>
			<td>
				<p>This file is used to specify to adjust the&nbsp;dvmt&nbsp;growth factors and is optional (only needed if user wants to modify the values). The file is used in the Initialize (VETravelPerformance), CalculateBaseRoadDvmt and CalculateFutureRoadDvmt modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">marea_congestion_charges.csv</a></p>
			</td>
			<td>
				<p>This file is used to specify the charges of vehicle travel for different congestion levels and is optional. The file is used in the Initialize (VETravelPerformance) and CalculateRoadPerformance modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">marea_dvmt_split_by_road_class.csv</a></p>
			</td>
			<td>
				<p>This file is used to specify the&nbsp;dvmt&nbsp;split for different road classes and is optional. The file is used in the Initialize (VETravelPerformance) and CalculateBaseRoadDvmt modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">marea_lane_miles.csv</a></p>
			</td>
			<td>
				<p>This file contains inputs on the numbers of freeway lane-miles and arterial lane-miles and is used in the AssignRoadMiles module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">marea_operations_deployment.csv</a></p>
			</td>
			<td>
				<p>This file is used to specify the proportion of&nbsp;dvmt&nbsp;affected by operations for different road classes and is optional. The file is used in the Initialize (VETravelPerformance) and CalculateRoadPerformance modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">marea_speed_smooth_ecodrive.csv</a></p>
			</td>
			<td>
				<p>This input file supplies information of deployment of speed smoothing and&nbsp;ecodriving&nbsp;by road class and vehicle type and is used in the CalculateMpgMpkwhAdjustments module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">marea_transit_ave_fuel_carbon_intensity.csv</a></p>
			</td>
			<td>
				<p>This file is used to specify the average carbon intensity of fuel used by transit and is optional. The file is used in the Initialize (VETravelPerformance) module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">marea_transit_biofuel_mix.csv</a></p>
			</td>
			<td>
				<p>This file is used to specify the biofuel used by transit and is optional. The file is used in the Initialize (VETravelPerformance) and CalculateCarbonIntensity modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">marea_transit_fuel.csv</a></p>
			</td>
			<td>
				<p>This file is used to specify the transit fuel proportions and is optional. The file is used in the Initialize (VETravelPerformance) and CalculateCarbonIntensity modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>VE Default</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">marea_transit_powertrain_prop.csv</a></p>
			</td>
			<td>
				<p>This file is used to specify the mixes of transit vehicle powertrains and is optional. The file is used in the Initialize (VETravelPerformance) and CalculatePtranEnergyAndEmissions modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>VE Default</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">marea_transit_service.csv</a></p>
			</td>
			<td>
				<p>This file contains annual revenue-miles for different transit modes for metropolitan area and is used in the AssignTransitService module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td colspan="5">
				<p><a id="region"><strong>Region</strong></a></p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">other_ops_effectiveness.csv</a></p>
			</td>
			<td>
				<p>This file is used to specify the delay effects of operations in different road classes and is optional (only needed if user wants to modify the values). The file is used in the Initialize (VETravelPerformance) and CalculateRoadPerformance modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">region_ave_fuel_carbon_intensity.csv</a></p>
			</td>
			<td>
				<p>This file&nbsp;is used to specify the average carbon density for different vehicle types and is optional (only needed if user wants to modify the values). The file is used in the Initialize (VETravelPerformance) and CalculateCarbonIntensity modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">region_base_year_dvmt&nbsp;.csv</a></p>
			</td>
			<td>
				<p>Base year highway truck&nbsp;dvmt&nbsp;for region. This input file is OPTIONAL. It is only needed if the user wants to adjust heavy truck&nbsp;dvmt&nbsp;for base year</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">region_carsvc_powertrain_prop.csv</a></p>
			</td>
			<td>
				<p>This file&nbsp;is used to specify the powertrain proportion of car services and is optional. The file is used in the Initialize (VETravelPerformance), AssignHhVehiclePowertrain and AdjustHhVehicleMpgMpkwh modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">region_co2e_costs.csv</a></p>
			</td>
			<td>
				<p>Environmental and social cost of CO2e emissions per metric ton</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>VE Default</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">region_comsvc_ave_veh_age.csv</a></p>
			</td>
			<td>
				<p>The average vehicle age of commercial vehicles</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>VE Default</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">region_comsvc_lttrk_prop.csv</a></p>
			</td>
			<td>
				<p>This file supplies data for the light truck proportion of commercial vehicles and is used in the CalculateComEnergyAndEmissions module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">region_comsvc_powertrain_prop.csv</a></p>
			</td>
			<td>
				<p>This file is used to specify the powertrain proportion of commercial vehicles and is optional. The file is used in the Initialize (VEPowertrainsAndFuels) and CalculateComEnergyAndEmissions modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>VE Default</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">region_hh_ave_driver_per_capita.csv</a></p>
			</td>
			<td>
				<p>This file contains the&nbsp;target ratio of drivers each age group.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">region_hvytrk_powertrain_prop.csv</a></p>
			</td>
			<td>
				<p>The&nbsp;file is used to specify the powertrain proportion of&nbsp;heavy duty&nbsp;trucks and is optional. The file is used in the Initialize (VEPowertrainsAndFuels) and CalculateComEnergyAndEmissions modules.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>SANDAG Modelers</p>
			</td>
		</tr>
		<tr>
			<td>
				<p><a href="">region_prop_externalities_paid.csv</a></p>
			</td>
			<td>
				<p>&nbsp;file supplies data for climate change and other social costs and is used in the CalculateVehicleOperatingCost module.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
			<td>
				<p>VE Default</p>
			</td>
		</tr>
	</tbody>
</table>

<a href="#top">Go To Top</a>

[Next Section: Output Files](output-files)