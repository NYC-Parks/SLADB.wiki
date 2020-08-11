**sp_m_tbl_ref_calendar** - This stored procedure merges (ie. inserts, updates, deletes) generated date records for dates approximately one year into the future into the table tbl_ref_calendar.   

**sp_m_tbl_sla_season_date** - This stored procedure merges (ie. inserts, updates, deletes) season date values from tbl_ref_sla_season_definition and tbl_sla_season into tbl_sla_season_date. The purpose of this stored procedure is to ensure that seasons always start on a Sunday and end on a Saturday, with the effective start and end dates taken into account, regardless of where they fall within the season.

**sp_m_tbl_ref_unit** - This stored procedure merges (ie. inserts, updates, deletes) unit records from the r5objects table in AMPS that have obj_class values of 'GREENST', 'ZONE', 'PLGD', and 'PARK' into tbl_ref_unit. 

**sp_i_tbl_sla_season_change** - 

**sp_i_tbl_unit_sla_season** -

**sp_u_tbl_sla_season** - 