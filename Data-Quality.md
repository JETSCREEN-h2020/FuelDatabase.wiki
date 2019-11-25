The development of the data schema will be documented on the JETSCREEN Github wiki. The documentation includes a description of the data schema structure, keywords and conventions.
Furthermore, several scripts are developed to ensure data quality in the following points:
. Validity: Conformity to a schema, mandatory fields (e.g. test_method, unit, value) for each property,
. Accuracy: Conformity to references ("gold standards") ensured by keyword checking,
. Completeness: Empty elements / as regards to a certain reference scheme considered as complete ensured by verifying that each value has a unit (no missing element),
. Consistency: Eliminate double records (e.g. there must not be two units for the same value) issues are caused by several sources contradicting themselves, because they have been written at different time for example, 
. Uniformity: Content harmonization ensured by checking units in comparison with a unit reference list
The actual data quality report will be handed to the user of the database by request.

### [Back -- Schema Philosophy](https://github.com/JETSCREEN-h2020/FuelDatabase/wiki/JETSCREEN-Schema-philosophy)