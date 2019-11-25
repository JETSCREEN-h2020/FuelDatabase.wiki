The properties part contains all the properties, in the following described by the keyword extracted from fuel quality reports:
```javascript
"property": {  # properties starts
		"saybolt_color":[],
		"acidity_total": [],
		"distillation": [
			{
				"test_method": ...., 
				"volume_evaporated_unit": "%", 
				"volume_evaporated_value": 0.0, 
				"unit": "C", 
				"value": ....
			},
			....
			{
				"test_method": ...., 
				"volume_evaporated_unit": "%", 
				"volume_evaporated_value": 100.0, 
				"unit": "C", 
				"value": ....
			}
		]
		"distillation_residue": [], 
		"distillation_loss": [],
		"distillation_t50-t10": [], 
		"distillation_t90-t10": [],
		"distillation_simulated": [],
		"flash_point": [],
		"density_divided_by_API_by_meter": [],
		"density": [],
		"vapor_pressure": [],
		"surface_tension": [],
		"lubricity_BOCLE": [],
		"lubricity_HFRR": [],
		"lubricity_SRBOCLE": [],
		"freezing_point": [],
		"viscosity_kinematic": [],
		"net_heat_of_combustion": [],
		"ignition_delay": [],
		"derived_cetane_number": []
		"cetane_index": [],
		"msep": [],		
		"smoke_point": [],
		"specific_heat_capacity": [],
		"copper_strip_corrosion": [],
		"thermal_stability_breakpoint": [],
		"thermal_stability_tube_deposit_rating": [],
		"thermal_stability_maximum_pressure_drop": [],
		"isentropic_bulk_modulus": [],
		"thermal_conductivity": [],
		"water_solubility": [],
		"dielectric_constant": [],
		"electrical_conductivity_vs_SDA_concentration"": [],
		"electrical_conductivity_vs_SDA_concentration"": [],
		"storage_stability": [],
		"fuel_stability": [],
		"upper_explosion_limit": [],
		"lower_explosion_limit": [],
		"autoignition_hot_flame_temperature": [],
		"autoignition_hot_flame_lag_time": [],
		"autoignition_cool_flame_temperature": [],
		"autoignition_cool_flame_lag_time": [],
		"autoignition_barometric_pressure": [],
		"autoignition_reaction_threshold_temperature": [],
		"hot_surface_ignition_temperature": [],
		"material_compatibility": []
	}  # properties end
}
```
### Mandatory Keyword for Properties
There are three mandatory keywords in each JSON:
* test
* Test_method: The method with which that fuel was tested for that property.
* Unit: contains the unit of that property.
* Value: A numerical value
Example of a JSON Object - mandatory elements:
```javascript
"saybolt_color": [
	{
# test method for the current property (saybolt color)
		"test_method": "D156",	
# unit of the measured property (either 'traditional' as m, kg, s,... or 'rating' or 'effect')
		"unit": "rating",
# value for the measured property (float or string (if a range, an inequality or an uncertainty on the value is given)
		"value": 27.0
	}
],
```
Property = array of dictionaries
If the same fuel property is tested with a different test method, we can directly append a similar dictionary structure to the already existing one:
```javascript
"hydrogen_content": [
	{
		"test_method": "D5291", 
		"unit": "mass%", 
		"value": 14.75
	}, 
	{
		"test_method": "D3701", 
		"unit": "mass%", 
		"value": 14.94
	}
],
```

Additional keywords
* Apart from the three mandatory keywords, there are some other keywords that describe that property:
* Information: additional information about the property (can be useful when a property has several values with unkown test methods or for giving more detail about a preperty)
* Temperature_unit and Temperature_value:  The unit and value of temperature at which the corresponding property has been tested (useful for temperature-depending properties, for which several measurements at different temperatures can be done)
* The principle is valid for other dependencies: concentration (electrical conductivity), frequency (dielectric constant), evaporated volume (distillation), time (storage stability), etc.
* Uncertainty: The property value is subject to variation (±)
Recap property array of dictionaries for JSON fuel file

```javascript
"vapor_pressure": 
[	 
	{
		"test_method": "D6378", 
		"temperature_unit": "C", 
		"temperature_value": 20.0, 
		"unit": "psi", 
		"value": 0.07, 
		"information": "Absolute"
	},
	{
		"test_method": "D6378",
		"temperature_unit": "C",
		"temperature_value": 40.0,
		"unit": "psi",
		"value": 26.5,
		"information": "absolute",
	}
]
```

### https://github.com/JETSCREEN-h2020/FuelDatabase/wiki/JETSCREEN-Schema-philosophy[Back -- Schema Philosophy]