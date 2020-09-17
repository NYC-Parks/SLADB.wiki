**trg_ai_tbl_change_request** - This after insert trigger is fired when a user submits an entry into the tbl_change_request table. A corresponding record for the inserted change request is added to tbl_change_request_status and then executes sp_u_tbl_change_request.

**trg_ii_tbl_change_request** - This instead of insert trigger is fired when a user submits an entry into the tbl_change_request table. The trigger calculates the effective_start_adj date and then inserts the record (with this value) into tbl_change_request. This trigger also prevents duplicate change requests from being submitted for a unit if an existing one with a status of "submitted" already exists.

**trg_fu_tbl_change_request** - This for update trigger is fired when a user updates the value of the sla_change_status column in tbl_change_request. A corresponding record for the updated change requests is added to tbl_request_status if the sla_change_status. It also ensures that records never move from a terminal status of 4 (Invalid) to 2 (Approved) or 3 (Rejected) in the tbl_change_request table.

**trg_ai_tbl_change_request_status** - This after insert trigger is fired and checks whether a new record with an sla_change_status = 2 has been inserted into tbl_change_request_status. If so, then the trigger executes sp_i_tbl_unit_sla_season.

**trg_ai_tbl_sla_season_change** - This after insert trigger is fired when an admin submits an entry to the tbl_sla_season_change table, which signifies the discontinuation of a season and the replacement with a new season. Existing units in tbl_unit_sla_season are updated to set effective equal to 0 and the effective_to date equal to the next closest Saturday. Additionally, a new entry is inserted for all the above records for these units with effective equal to 1 and effective_from date equal to the next closest Sunday, referencing the new season.

**trg_ai_tbl_sla_season** - This after insert trigger is fired when an admin submits a new entry into the tbl_sla_season table. The trigger inserts two, one for the start of the season and one for the end of the season, records into the tbl_ref_season_definition table for year round seasons only. If these season is not year-round then the user must manually define the start and end dates of that season.

**trg_fu_tbl_sla_season** - This for update trigger is fired when an admin discontinues an existing season in the tbl_sla_season table by setting the value of effective from 1 to 0. The trigger updates the effective_start in the tbl_sla_season_dates table to the current date and the date equal to the next closest Saturday of effective_to date. The trigger also updates the 

**trg_au_tbl_ref_unit** - This after update trigger is fired when the unit_status in the tbl_ref_unit table changes from the value of ‘I’ to a value of ‘D’ signalling that it has been decommissioned in AMPS. The trigger updates the table tbl_unit_sla_season table and sets the value of effective to 0 and the value of effective_to equal to the date of next closest Saturday.

**trg_ai_tbl_unit_sla_season** - This after insert trigger is fired after a new record is inserted into tbl_unit_sla_season when there is an approved change request in tbl_change_request_status. For the unit records being replaced, the trigger sets the value of effective equal to 0 and sets the effective_end date equal to one day before the effective_start_adj date of the approved change request.

**trg_fu_tbl_unit_sla_season** - This for update trigger is fired when a record is updated in the tbl_unit_sla_season table. The trigger updates the updated_date_utc column of the tbl_unit_sla_season table.

**trg_ai_tbl_ref_calendar** - This after insert trigger is fired when the system inserts new records into the tbl_ref_calendar table. It updates the row include the rank of day within a specific month and year (example: the last Monday of May).

**trg_ai_tbl_ref_sla** - This after insert trigger is fired when an administrator adds new record(s) into the tbl_ref_sla table. It inserts new rows into the tbl_ref_sla_code table to make sure that the number of rows in this table is equivalent to the number of rows in tbl_ref_sla squared.

**trg_ii_tbl_ref_season_definition** - This instead of insert trigger validates the information being input into the tbl_ref_season_definition table. The validation is based on the value of the date_ref_fixed column. It includes checking that the information for the required columns has been entered, removes any extraneous information and returns an error if the correct information has not been provided.