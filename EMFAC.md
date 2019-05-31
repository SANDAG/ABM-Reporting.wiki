# EMFAC
The EMFAC project contains SQL objects used to create inputs to the EMFAC program from the EMFAC and Activity-Based Travel Model databases.


## SQL Objects
| Object | Name | Category | Description | 
| --- | --- | --- | --- |
| table - SQL | [emfac].[emfac_vehicle_class] | intermediary object | EMFAC vehicle classes used in EMFAC program by EMFAC versions |
| table - SQL | [emfac].[sandag_vehicle_class] | intermediary object | assignment SANDAG vehicle classes used in EMFAC program |
| table - SQL | [emfac].[emfac_default_vmt] | intermediary object | default EMFAC run VMT |
| table - SQL | [emfac].[emfac_vehicle_map] | intermediary object | mapping of EMFAC vehicle classes to SANDAG vehicle classes |
| table valued function - SQL | [emfac].[fn_emfac_2014_vmt_map] | intermediary object | EMFAC 2014 function mapping SANDAG vehicle classes to EMFAC vehicle classes using the EMFAC vehicle class default VMT for a given year |
| table valued function - SQL | [emfac].[fn_emfac_2017_vmt_map] | intermediary object | EMFAC 2017 function mapping SANDAG vehicle classes to EMFAC vehicle classes using the EMFAC vehicle class default VMT for a given year |
| table valued function - SQL | [emfac].[fn_get_unassigned_vmt] | intermediary object | EMFAC function returning default VMT of unmapped EMFAC vehicle classes for a given EMFAC version and a given year |
| stored procedure - SQL | [emfac].[sp_emfac_2014_vmt] | VMT | network-based EMFAC 2014 VMT |
| stored procedure - SQL | [emfac].[sp_emfac_2017_vmt] | VMT | network-based EMFAC 2017 VMT |
| stored procedure - SQL | [emfac].[sp_emfac_2014_vmt_speed] | VMT  | network-based EMFAC 2014 VMT by speed bin |
| stored procedure - SQL | [emfac].[sp_emfac_2017_vmt_speed] | VMT  | network-based EMFAC 2017 VMT by speed bin |
