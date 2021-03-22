# Using useeior
Example scripts for building models, calculating results, and exporting model data can be found in [examples](https://github.com/USEPA/useeior/tree/master/examples).

To build a model based on a model specification file use:

> model <- useeior::buildModel('USEEIOv2.0') # USEEIOv2.0 is the name of the model config .yml file


## Changing Model Parameters

Model specifications can be modified by adjusting parameters within the appropriate model config file (.yml) located in [inst/extdata](https://github.com/USEPA/useeior/tree/master/inst/extdata). A sample is provided below. A config file must include each of the components shown below.
Static source files for satellite tables and indicators must be stored locally or can be downloaded from Data Commons. See [Data Storage](https://github.com/USEPA/useeior/wiki/Data-Storage) for more details.

### Base Model Specs
```
Model: "USEEIOv2.0" # Name matches the name of the .yml file
BaseIOSchema: 2012 
BaseIOLevel: "Detail"
IOYear: 2012 # Year for IO data
PrimaryRegionAcronym: "US"
ModelRegionAcronyms: ["US"]
ModelType: "US"
ModelSource: "BEA"
BasePriceType: "PRO" #producer
BasewithRedefinitions: FALSE
CommoditybyIndustryType: "Commodity"
ScrapIncluded: FALSE
DisaggregationSpecs: "WasteDisaggregation" # Name of disaggregation .yml file, or null
```
### Satellite Tables
```
SatelliteTable:
  WAT: # Abbreviation for SatelliteTable
    FullName: "Water withdrawals"
    Abbreviation: "WAT"
    StaticSource: TRUE # Set to FALSE to develop data dynamically through useeior or other packages
    StaticFile: "flowsa/FlowBySector/Water_national_2015_m1_v0_0_2_4b362ba.parquet" # Location of the StaticFile within the local data directory
    FileLocation: "DataCommons" 
    DataYears: [2015]
    Locations: ["US"]
    SectorListSource: "NAICS"
    SectorListYear: 2012
    SectorListLevel: "6"
    OriginalFlowSource: "FEDEFLv1.0.6"
    ScriptFunctionCall: "getFlowbySectorCollapsed" # Indicates a specific useeior function to call to generate the satellite table, if null the satellite table will be loaded directly based on the StaticFile
    ScriptFunctionParameters: null # optional
```
### Indicators
```
Indicators:
  Acidification:
    Name: "Acidification Potential"
    Code: "ACID"
    Group: "Impact Potential"
    Unit: "kg SO2 eq"
    SimpleUnit: "Kilograms Sulphur Dioxide (SO2)"
    SimpleName: "Acid Rain"    
    StaticSource: TRUE
    StaticFile: "lciafmt/traci_2_1/TRACI_2.1_v0_4_1_3ac9243.parquet" # Location of the StaticFile within the local data directory
    FileLocation: "DataCommons"
    ScriptFunctionCall: "getImpactMethod" # Indicates a specific useeior function to call to generate the satellite
    ScriptFunctionParameters: 
      indicators: ["Acidification"]
```
### Demand Vectors
```
DemandVectors:
    Consumption:
      Type: "Consumption"
      Year: 2012
      System: "Complete"
      Location: "US"
```

## Disaggregation
USEEIO is designed to enable a reproducible, automated approach to disaggregating sectors in EEIO models. Disaggregation specifications are included within the package for selected sectors. When a disaggregation is applied, a single sector is divided into two or more sectors enabling a greater level of detail in the model. Current disaggregation specs include:
- Disaggregation of [Waste Management and remediation services](https://github.com/WesIngwersen/USEEIO_team/blob/master/documentation/USEEIOv2.0_p2.md) (Detailed model, 562000)

Further details on disaggregation methods can be found in [Disaggregation of Sectors](https://github.com/USEPA/useeior/wiki/Disaggregation-of-Sectors)