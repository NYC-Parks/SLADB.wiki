**fn_getdate(@date, @start)** - This function calculates the date of next closest Saturday (end) to the input date if the @start value is 0 and the date of next closest Sunday (start) to the input date if the @start value is 1.

**fn_season_change_justification(@old_season_id, @new_season_id)** - This function generates a change request justification to insert a record into tbl_change_request in the event that all records in a current season are being moved to a replacement season using the tbl_season_change table. 

**fn_sla_code_valid(@season_id)** - This table valued function returns the valid SLAs for a selected season. A season that is year round, may only be assigned SLAs that are also year round.