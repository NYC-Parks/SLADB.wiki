**trg_i_tbl_change_request_status** - This insert trigger is fired when a user submits an entry into the tbl_change_request table in order to track that the initial submission was made. It will always insert a value of 1 for the sla_change_status column.

**trg_i_tbl_sla_season_change** - This insert trigger is fired when an admin submits an entry to the tbl_sla_season_change table, which signifies the discontinuation of a season and the replacement with a new season. Existing units in tbl_unit_sla_season are updated to set effective equal to 0 and the effective_to date equal to the next closest Saturday. Additionally, a new entry is inserted for all the above records for these units with effective equal to 1 and effective_from date equal to the next closest Sunday, referencing the new season.

**trg_i_tbl_sla_season** - This insert trigger is fired when an admin submits a new entry into the tbl_sla_season table. The trigger inserts two, one for the start of the season and one for the end of the season, records into the tbl_ref_season_definition table for year round seasons only. If these season is not year-round then the user must manually define the start and end dates of that season.

**trg_u_tbl_sla_season** - This update trigger is fired when an admin discontinues an existing season in the tbl_sla_season table by setting the value of effective from 1 to 0. The trigger updates the effective_start in the tbl_sla_season_dates table to the current date and the date equal to the next closest Saturday of effective_to date. The trigger also updates the 

**trg_i_tbl_change_request** - This insert trigger is fired when a user inserts a new value equal to 2 (Approved) into the tbl_change_request_status table. If record exists for this unit in tbl_unit_sla_season, trigger will update the following for the existing record: value of the effective column to 0 and the value of the effective_to column to the next closest Saturday. It will also insert a new record into the tbl_unit_sla_season table for the newly approved SLA and Season combination for a given unit.

**trg_u_tbl_ref_unit** - This update trigger is fired when the unit_status in the tbl_ref_unit table changes from the value of ‘I’ to a value of ‘D’ signalling that it has been decommissioned in AMPS. The trigger updates the table tbl_unit_sla_season table and sets the value of effective to 0 and the value of effective_to equal to the date of next closest Saturday.

**trg_i_tbl_unit_sla_season** - This insert trigger is fired when a new record is inserted into the tbl_unit_sla_season table to 

**trg_i_tbl_ref_calendar** - This insert trigger is fired when the system inserts new records into the tbl_ref_calendar table. It updates the row include the rank of day within a specific month and year (example: the last Monday of May).

**trg_i_tbl_ref_sla** - This insert trigger is fired when an administrator adds new record(s) into the tbl_ref_sla table. It inserts new rows into the tbl_ref_sla_code table to make sure that the number of rows in this table is equivalent to the number of rows in tbl_ref_sla squared.