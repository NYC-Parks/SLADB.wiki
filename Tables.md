# Reference Tables

### tbl_ref_calendar
This table stores date values and their corresponding characteristics that are used for translating dates from the tbl_ref_date_definition table.

### tbl_ref_sla
This is table stores the alphabetic codes for SLAs, the corresponding descriptions and integer values representing the minimum and maximum number of days required to fulfill the SLA in a given week. Values in this table should generally remain unchanged, however, updates or additions may be made at the request of Legal, the Chief Operating Officer, First Deputy Commissioner or the Commissioner.

### tbl_ref_sla_change_status
This table stores unique numeric codes and the corresponding description of the status. Values in this table should generally remain unchanged, however, updates to descriptions or additions may be made at the request of Legal, the Chief Operating Office, First Deputy Commissioner or the Commissioner.

###tbl_ref_sla_code
This is table stores unique integer values that are used to preserve the cardinality between the date_category_id and the sla_code columns in the tbl_ref_season_transalation table.

### tbl_ref_season_category
This table stores numeric codes and descriptions for the generalized periods for each season (ex: season or offseason). This table should generally remain unchanged.

### tbl_ref_sla_season_date_type
This table stores unique numeric codes, the numeric code indicating the season category and descriptions for both the starting and ending periods for each season (ex: season or offseason). This table should generally remain unchanged.

### tbl_ref_sla_season_day_name
This table stores the names and integer identifier for the days of the week and a column indicating how the day adjustments should be made when calculating intervals of time that start on Sunday and end on Saturday. This table will not change.

### tbl_ref_sla_season_day_rank
This table stores alphanumeric codes for the rank of a day in a month (example: “The first Monday of the month.”) and description of the day rank. The day rank description is generic, but is intended to have values in curly brackets {} replaced in the front end. This table will not change.

### tbl_ref_sla_season_definition
This table stores unique numeric codes, a season identifier and  information about how to compose dates for that particular season. Additions to this table may be made by a select group of users that include Legal, the Chief Operating Office, First Deputy Commissioner or the Commissioner.

### tbl_ref_sla_season_month_name
This table stores the names and integer identifier for the months of the year. This table will not change.

### tbl_ref_sla_translation
This table stores every combination of the alphabetic codes for SLAs (one for in-season and one for the offseason) from the tbl_ref_sla table as well as a new coded value representing each unique combination.  SLAs are now required to be represented by coded values because they may be seasonally adjusted. 
 
### tbl_ref_unit
This table stores unique alphanumeric codes, the corresponding description and other important information about park units. The values in this table updated once a day through a merge (delta check) with the r5objects table in AMPS. Values in this table should generally remain unchanged, however, updates to descriptions, statuses or additions may be made at the request of Legal, the Chief Operating Office, First Deputy Commissioner or the Commissioner.

### tbl_ref_sla_season
This table stores a unique numeric code for a season, a description of a season and a binary of whether the season is active. Values in this table should generally remain unchanged, however, updates to descriptions or additions may be made at the request of Legal, the Chief Operating Office, First Deputy Commissioner or the Commissioner.

### tbl_ref_sla_change_justification (NOT ADDED)
This table stores unique numeric codes and the corresponding description of the justification. Values in this table should generally remain unchanged, however, updates to descriptions or additions may be made at the request of Legal, the Chief Operating Office, First Deputy Commissioner or the Commissioner.

# Data Tables

### tbl_sla_change_request
This table stores a change request identification number, the alphanumeric code for a unit, a numeric code for the type of change being requested, a numeric code for the season change being requested (if applicable), the alphabetic code for the SLA change being requested (if applicable), a numeric code for the justification and a written justification that describes why an SLA should be changed. Values in this table can be updated or added through the frontend at the request a Borough Commissioner, Borough Chief, Deputy Chief or a Borough Analyst.

### tbl_sla_change_request_justification
This table stores a change request identification number and description of the associated justification(s) that are required to make a decision about the status of a change request. Values in this table can be updated or added through the frontend at by a Borough Analyst.

### tbl_sla_change_request_status
This table stores a change request identification number, the status of the change request status, the date stamp of the status change and the employee registration number (ERN) of the submitter. The status values in this table can be changed by specific individuals or groups which have been predetermined. For example, only the COO or FDC can approve a request.

### tbl_sla_season
This table stores numeric codes and descriptions of SLA seasons as well as an indicator of whether the season record is still active. Values in this table can be updated or added through the frontend at the request of Legal, the Chief Operating Office, First Deputy Commissioner or the Commissioner.

### tbl_sla_season_change
This table stores the numeric codes associated with the old and new season_id if a season is 

### tbl_sla_season_date
This table stores numeric codes and descriptions of SLA seasons as well as an indicator of whether the season record is still active. Values in this table can be updated or added through the frontend at the request of Legal, the Chief Operating Office, First Deputy Commissioner or the Commissioner.

### tbl_unit_sla_season
This table stores the alphanumeric code for a unit, the alphabetic code for the SLA, the numeric code for the season, the date when the record became active and a binary indicator of whether the record is the most current for a given site. Once a terminal change request status is reached in the tbl_sla_change_request_status table, updated records are inserted into this table. An example of a terminal status is “Approved.”
