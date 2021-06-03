## Purpose 

USEEIO is designed to enable a reproducible, automated approach to disaggregating sectors in EEIO models. This method provides the ability to disaggregate sectors down to 6-digit NAICS granularity instead of relying on BEA sector designations, as well as providing a framework for disaggregation beyond 6-digit NAICS when data is available. It also provides a framework to create a summary level model with specific sectors disaggregated to the detail level, or to disaggregate sectors beyond 6-digit NAICS when data is available. The disaggregation procedure is meant to be iterative; as new public datasets are identified they can be added to the framework for further disaggregation.

## Approach

One or more disaggregations are defined within a model configuration file using the parameter `DisaggregationSpecs` and pointing to a disaggregation configuration file (yml), along with supporting MakeFile(csv), UseFile(csv), and EnvFile(csv), in the [inst/extdata/disaggspecs](https://github.com/USEPA/useeior/tree/master/inst/extdata/disaggspecs). The [disaggregation configuration](https://github.com/USEPA/useeior/blob/master/format_specs/DisaggregationSpecification.md) file specifies further details regarding the disaggregation and the source data to use for disaggregation. Example `DisaggregationSpecs: "WasteDisaggregation"`. No further changes are needed to build the model; if this parameter is present, disaggregation is performed at multiple points during model development. This ensures that disaggregated and non-disaggregated models can be built and compared with all other model specifications remaining identical.
The OriginalSectorCode must be identified within the disaggregation configuration, while disaggregated sector codes (USEEIO_Code) and names (USEEIO_Name) are listed in the file pointed to by the disaggregation configuration parameter `SectorFile`. 

### Make
The values for the disaggregation configuration parameter `MakeFile` are specified in a Make_Disaggregation file which follows the [Disaggregated Make table format](https://github.com/USEPA/useeior/blob/master/format_specs/DisaggregationSpecification.md#disaggregated-make-format)

###### Make Disaggregation Components

Four distinct components are required for a complete disaggregation of the Make table. These components are specified by the IndustryCode and CommodityCode combinations in the first two columns, and are as follows: 

*Default Allocation Values*: The default allocation values assigned to the disaggregated commodities when a specific value is not specified in one of the other components for that specific commodity. To designate a default allocation value, the IndustryCode column must contain the code for the original (aggregate) industry to be disaggregated, while the CommodityCode column must contain the code for each of the newly disaggregated commodities. The sum of the allocation values in this section must equal 1. 

                                                              [Insert Default Allocation Values Figure]

*Commodity Allocation Values*: Allocation values used to distribute the production of the newly disaggregated commodities by industries. To designate a commodity allocation value, the IndustryCode column must contain the code for an industry that does not correspond to the original (aggregate industry) nor to the newly disaggregated industries, while the CommodityCode column must contain the code for one (or more) of the newly disaggregated commodities. The sum of the allocation values by industry must equal 1. 

                                                              [Insert Commodity Allocation Values Figure]
                                                              
*Industry Allocation Values*: Allocation values used to distribute the production of commodities by the newly disaggregated industries. To designate an industry allocation value, the IndustryCode column must contain the code for the newly disaggregated industries, while the CommodityCode column must contain a that does not correspond to the original (aggregate) commodity nor the newly disaggregated commodities. The sum of the allocation values by commodity must equal 1.

                                                              [Insert Industry Allocation Values Figure]
                                                              
*Intersection Allocation Values*: Allocation values used to distribute the production of the newly disaggregated commodities by the newly disaggregated industries. To designate an intersection allocation value, both the IndustryCode column and CommodityCode column must contain the codes for the newly disaggregated industries and commodities (respectively).  The sum of the all the intersection allocation values by must equal 1.

                                                              [Insert Intersection Allocation Values Figure]

### Use
Details on the disaggregation of the use table are found in the file pointed to by the disaggregation configuration parameter `UseFile`. This file must be in [Disaggregated Use table format](https://github.com/USEPA/useeior/blob/master/format_specs/DisaggregationSpecification.md#disaggregated-use-format).

### Satellite
Details on the disaggregation of satellite tables are found in the file pointed to by the disaggregation configuration parameter `EnvFile`. This file must be in [Disaggregated Satellite table format](https://github.com/USEPA/useeior/blob/master/format_specs/DisaggregationSpecification.md#disaggregated-satellite-table-format)