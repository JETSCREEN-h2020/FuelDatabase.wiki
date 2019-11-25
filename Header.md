The header contains the meta information about the fuel, the version of the schema is specified, fuel meta data like the fuel_ID, the constituents of the blend, the origin of the information and a  change history. 
```javascript
"header": { #header starts
	“schema_id” : “IS given by schema developer (to be defined)”,
	"name": "name of the fuel",
	"fuel_ID": "ID given by JETSCREEN consortium",
	"description": "A short description of the fuel",
	"blend": [
		{
			"name": "Name of constituent 1",
			"fuel_ID": "ID already given for constituent 1",
			"amount": {
				"value": "amount of constituent 1 in fuel",
				"unit": "unit"
			}
		},
		...
	   {
			"name": "Name of constituent N",
			"fuel_ID": "ID already given for constituent N",
			"amount": {
				"value": "amount of constituent N in fuel",
				"unit": ""
			}
		}
	],
	"author": "Name of the person who created this fuel",
	"timestamp": "Date and time when it was created",
	"version": "version number",
	"updates": [
		{
			"modification": "State the modification 1 here",
			"author": "Name of the modifier",
			"timestamp": "Date and time of modification 1",
			"version": "version number for modification 1"
		},
		...
		{
			"modification": "State the modification N here",
			"author": "Name of the modifier",
			"timestamp": "Date and time of modification N",
			"version": "version number for modification N"
		}
	],
		"main_source":  #original source file information
		"file": "Name of the file where the fuel data is taken  
			   from",
		"page": "page numbers in file",
		"original_fuel_ID": [
			"corresponding IDs listed in the file"
		]
	}
```

### [Back -- Schema Philosophy](https://github.com/JETSCREEN-h2020/FuelDatabase/wiki/JETSCREEN-Schema-philosophy)