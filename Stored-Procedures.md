**usp_m_tbl_sla_season_date** - This stored procedure merges (ie. inserts, updates, deletes) season date values from tbl_ref_sla_season_definition and tbl_sla_season into tbl_sla_season_date. The purpose of this stored procedure is to ensure that seasons always start on a Sunday and end on a Saturday, with the effective start and end dates taken into account, regardless of where they fall within the season.

**usp_m_tbl_ref_unit** - This stored procedure merges (ie. inserts, updates, deletes) unit records from the r5objects table in AMPS that have obj_class values of 'GREENST', 'ZONE', 'PLGD', and 'PARK' into tbl_ref_unit. 

**usp_u_tbl_ref_unit** - This stored procedure updates the unit_id of records that had their obj_code in AMPS changed (see r5objectupdate table) that have obj_class values of 'GREENST', 'ZONE', 'PLGD', and 'PARK' in tbl_ref_unit. 

**usp_i_tbl_ref_calendar** - This stored procedure inserts generated date records for dates approximately one year into the future into the table tbl_ref_calendar.   

**usp_i_tbl_unit_sla_season** - When the change request status is 2 (ie. approved) from tbl_change_request_status, this stored procedure inserts change requests from tbl_change_request where the effective_start_adj date is less than or equal to the current date into tbl_unit_sla_season.

**usp_u_tbl_unit_sla_season** - This stored procedure updates the value of the effective column based on the effective_end_adj date in tbl_unit_sla_season.

**usp_u_tbl_sla_season** - When an admin has set an effective_end date for a season, this stored procedure will set a season to have an effective value equal to '0' if the effective_end date is less than or equal to the current date.

**usp_u_tbl_change_request** - When a new change request is submitted, this stored procedure checks the validity of entry. This validation includes checking if the unit in the change request is not: decommissioned (unit_status = D), referencing a season that will no longer be effective (effective = 1) when the change request is supposed to become effective and making sure that a year round SLA is assigned to year round season only.