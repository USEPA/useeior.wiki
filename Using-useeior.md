# Using useeior
Example scripts for building models, calculating results, and exporting model data can be found in [examples](https://github.com/USEPA/useeior/tree/master/examples).

To build a model based on a model specification file use:

> model <- useeior::buildModel('USEEIOv2.0') # USEEIOv2.0 is the name of the model config .yml file

## Changing Model Parameters

Model specifications can be modified by adjusting parameters within the appropriate model config file (.yml) located in [inst/extdata/modelspecs](https://github.com/USEPA/useeior/tree/master/inst/extdata/modelspecs). See the details on all fields in the [ModelSpecifications.md](https://github.com/USEPA/useeior/blob/master/format_specs/ModelSpecification.md).
Static source files for satellite tables and indicators must be stored locally or can be downloaded from a remote source like the EPA Data Commons. See [Data Storage](https://github.com/USEPA/useeior/wiki/Data-Storage) for more details.

## Disaggregation
USEEIO is designed to enable a reproducible, automated approach to disaggregating sectors in EEIO models. Disaggregation specifications are included within the package for selected sectors. When a disaggregation is applied, a single sector is divided into two or more sectors enabling a greater level of detail in the model. Current disaggregation specs include:
- Disaggregation of [Waste Management and remediation services](https://github.com/USEPA/useeior/blob/master/inst/extdata/disaggspecs/WasteDisaggregation.yml) (Detailed model, 562000)

Further details on disaggregation methods can be found in [Disaggregation of Sectors](https://github.com/USEPA/useeior/wiki/Disaggregation-of-Sectors)