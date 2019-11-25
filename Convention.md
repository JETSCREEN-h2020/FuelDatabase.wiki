The main objective is to develop a consistent data schema, that can be easily extended but at the same time allows systematic queries of the data set. In the following section the conventions that are used and their rationale are explained.
1)	Each property and composition property is represented as an array:
* To enable easy and flexible inclusion of additional values e.g. from a different test method or repeated measurements.
* To facilitate the writing of generic programming script that is only loosely coupled to any specific property.
2)	The naming pattern for properties: propertyname_detail 
(e.g. distillation_residue, distillation_loss):
* facilitates queries
3)	Property arrays (like density as a function of the temperature) are represented as arrays of dictionaries: 

`---`
`"vapor_pressure": `
`[	 `
	`{`
		`"test_method": "D6378", `
		`"temperature_unit": "C", `
		`"temperature_value": 20.0, `
		`"unit": "psi", `
		`"value": 0.07, `
		`"information": "Absolute"`
	`},`
	`{`
		`"test_method": "D6378",`
		`"temperature_unit": "C",`
		`"temperature_value": 40.0,`
		`"unit": "psi",`
		`"value": 26.5,`
		`"information": "absolute",`
	`}`
`]`
`----`
* Supports the readability of the documents
* Facilitates the addition of new single measured values
* Facilitates the addition of new keywords/attributes to individual properties

### https://github.com/JETSCREEN-h2020/FuelDatabase/wiki/JETSCREEN-Schema-philosophy[Back -- Schema Philosophy]