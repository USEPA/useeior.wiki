Reviewing an example or reading the Help pages embedded in the package are the best ways to learn how to use useeior.
An example script covering a basic use for useeior can be found in [examples](https://github.com/USEPA/useeior/tree/master/examples). As a R package, useeior provides standard Help pages for all functions. More [advanced uses](#advanced-uses) include creating a new model by customizing a model configuration file or disaggregated the model.

# Basic Uses

To use useeior, attach the library

> library(useeior)

## See Available Models

To see all models with existing config files that can be built using useeior

> seeAvailableModels()

## Build a USEEIO Model

To build a model available in useeior, use:

> model <- buildModel('USEEIOv2.0') # USEEIOv2.0 is the name of the model config .yml file

To build a customized model, refer to [advanced uses](#advanced-uses).

## Validate, Calculate, Visualize or  Export a Model

Once a model is built, useeior provides a number of functions that take the model object. The following table lists these functions.
Read more about any of these functions by searching their names using the help menu inside your R editor.

Function Name | General Purpose
--- | ---
compareOutputandLeontiefXDemand | Validation
compareEandLCIResult | Validation
compareCommodityOutputandDomesticUseplusProductionDemand | Validation
compareCommodityOutputXMarketShareandIndustryOutputwithCPITransformation | Validation
writeModelforAPI | Export
writeModelMatrices | Export
writeModeltoXLSX | Export
writeSectorCrosswalkforAPI | Export
calculateEEIOModel | Result Calculation and Analysis
calculateFlowContributiontoImpact | Result Calculation and Analysis
calculateSectorContributiontoImpact | Result Calculation and Analysis
adjustResultMatrixPrice | Result Calculation and Analysis
normalizeResultMatrixByTotalImpacts | Result Calculation and Analysis
heatmapSatelliteTableCoverage | Visualization
barplotIndicatorScoresbySector | Visualization
barplot_fraction_Region | Visualization
heatmapSectorRanking | Visualization
plotMatrixCoefficient | Visualization

# Advanced Uses

## Changing Model Parameters
Model specifications can be modified by adjusting parameters within the appropriate model config file (.yml) located in [inst/extdata/modelspecs](https://github.com/USEPA/useeior/tree/master/inst/extdata/modelspecs). See the details on all fields in the [ModelSpecifications.md](https://github.com/USEPA/useeior/blob/master/format_specs/ModelSpecification.md).
Static source files for satellite tables and indicators must be stored locally or can be downloaded from a remote source like the EPA Data Commons. See [Data Storage](https://github.com/USEPA/useeior/wiki/Data-Storage) for more details.

## Disaggregation
USEEIO is designed to enable a reproducible, automated approach to disaggregating sectors in EEIO models. Disaggregation specifications are included within the package for selected sectors. When a disaggregation is applied, a single sector is divided into two or more sectors enabling a greater level of detail in the model. Current disaggregation specs include:
- Disaggregation of [Waste Management and remediation services](https://github.com/USEPA/useeior/blob/master/inst/extdata/disaggspecs/WasteDisaggregationDetail.yml) (Detailed model, 562000)

Further details on disaggregation methods can be found in [Disaggregation of Sectors](https://github.com/USEPA/useeior/wiki/Disaggregation-of-Sectors)

## Building Customized Models
To build a customized model, a model config file (.yml) and related aggregation/disaggregation config file (.yml) as well as data files must be prepared following the format of config files (.yml) and data files (.csv) located in [inst/extdata/modelspecs](https://github.com/USEPA/useeior/tree/master/inst/extdata/modelspecs), [inst/extdata/aggspecs](https://github.com/USEPA/useeior/tree/master/inst/extdata/aggspecs), and [inst/extdata/disaggspecs](https://github.com/USEPA/useeior/tree/master/inst/extdata/disaggspecs).

Once all the files are properly created and stored in the same folder, build the customized model use:

> model <- buildModel(modelname, configpaths)

where `modelname` is the name of the model config .yml file, and `configpaths` is a string vector of config and data file paths, for example:
```
configpaths <- file.path(customized_dir, # replace this with your desired directory
                         c("USEEIOv2.1.yml",
                           "ElectricityDisaggregation_Env.csv",
                           "ElectricityDisaggregation_Sectors.csv",
                           "ElectricityDisaggregationDetail_Use.csv",
                           "ElectricityDisaggregationDetail_Make.csv",
                           "ElectricityDisaggregationDetail.yml",
                           "ElectricityAggregationDetail.yml",
                           "WasteDisaggregation_Sectors.csv",
                           "WasteDisaggregation_Env.csv",
                           "WasteDisaggregationDetail_Use.csv",
                           "WasteDisaggregationDetail_Make.csv",
                           "WasteDisaggregationDetail.yml"))

```

