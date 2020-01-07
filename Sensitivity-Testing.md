The Sensitivity Testing project contains SQL objects, a Python project, and a formatted Excel template. The main output product is one of two formatted and populated Excel workbooks, one for single scenario sensitivity testing and one of multiple scenario sensitivity testing. These workbooks contain all sensitivity measures of interest along with some basic graphs for visual interpretation.


## Python
| File | Description | 
| --- | --- |
| `enviornment.yml` | conda environment used to run Sensitivity Testing python files |
| `main.py` | orchestrator file used to populate Sensitivity Testing Excel Workbooks |
| `settings.py` | settings file used to run Sensitivity Testing python files |


## Resources
| File | Description|
| --- | --- |
| `Multiple Scenarios Sensitivity_template.xlsx` | formatted Excel template to hold output from Sensitivity tests for multiple scenarios |
| `Scenario Sensitivity_template.xlsx` | formatted Excel template to hold output from Sensitivity tests for a single scenario |


## SQL Objects
| Object | Name | Category | Description | 
| --- | --- | --- | --- |
| stored procedure - SQL | [sensitivity].[sp_ifc_metrics] | highway network | calculate a highway network based metric of interest (vehicle hours delayed, vehicle hours traveled, vehicle miles traveled) by highway link functional class |

