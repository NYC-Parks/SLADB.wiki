| table_name                    | column_name                  | column_description   |   ordinal_position | is_nullable   | data_type      |
|:------------------------------|:-----------------------------|:---------------------|-------------------:|:--------------|:---------------|
| vw_sla_historic               | borough                      |                      |                  1 | YES           | nvarchar(1)    |
| vw_sla_historic               | district                     |                      |                  2 | YES           | nvarchar(15)   |
| vw_sla_historic               | unit_id                      | The unique identifier that represents an administrative geographic entity created for operational purposes that generally follows visible and identifiable features, such as man-made [fence or highway] or natural [cliff or water] physical features.                     |                  3 | NO            | nvarchar(30)   |
| vw_sla_historic               | effective_start_adj          |                      |                  4 | YES           | date           |
| vw_sla_historic               | effective_end_adj            |                      |                  5 | YES           | date           |
| vw_sla_historic               | sla_id                       | The alphanumeric, human-readable value for the SLA that is understood by the business owners.                     |                  6 | YES           | nvarchar(1)    |
| vw_sla_historic               | sla_min_days                 | The minimum number of days required to meet the given sla_id.                     |                  7 | YES           | int            |
| vw_sla_historic               | sla_max_days                 | The maximum number of days required to meet the given sla_id.                     |                  8 | YES           | int            |
| vw_sla_code_pivot             | sla_code                     | A numeric value assigned to each unique combination of sla_id that is assigned to a unit.                     |                  1 | NO            | int            |
| vw_sla_code_pivot             | in_season_sla                | The translation of the sla_code into the in-season sla_id.                    |                  2 | NO            | nvarchar(1)    |
| vw_sla_code_pivot             | off_season_sla               | The translation of the sla_code into the off-season sla_id.                       |                  3 | YES           | nvarchar(1)    |
| vw_sla_code_pivot             | year_round                   | A binary indicator of whether the season runs throughout the entire calendar year.                    |                  4 | YES           | bit            |
| vw_unit_sla_season_unassigned | unit_id                      | The unique identifier that represents an administrative geographic entity created for operational purposes that generally follows visible and identifiable features, such as man-made [fence or highway] or natural [cliff or water] physical features.                     |                  1 | NO            | nvarchar(30)   |
| vw_unit_sla_season_unassigned | unit_desc                    |                      |                  2 | YES           | nvarchar(80)   |
| vw_unit_sla_season_unassigned | unit_class                   |                      |                  3 | YES           | nvarchar(8)    |
| vw_unit_sla_season_unassigned | unit_mrc                     |                      |                  4 | YES           | nvarchar(15)   |
| vw_unit_sla_season_unassigned | unit_status                  |                      |                  5 | YES           | nvarchar(4)    |
| vw_unit_sla_season_unassigned | gisobjid                     |                      |                  6 | YES           | numeric(38,0)  |
| vw_unit_sla_season_unassigned | unit_commiss                 |                      |                  7 | YES           | datetime       |
| vw_unit_sla_season_unassigned | unit_updated                 |                      |                  8 | YES           | datetime       |
| vw_unit_sla_season_unassigned | unit_withdraw                |                      |                  9 | YES           | datetime       |
| vw_unit_sla_season_last_id    | unit_id                      | The unique identifier that represents an administrative geographic entity created for operational purposes that generally follows visible and identifiable features, such as man-made [fence or highway] or natural [cliff or water] physical features.                     |                  1 | NO            | nvarchar(30)   |
| vw_unit_sla_season_last_id    | sla_season_id                | The unique id assigned to each row of a data in tbl_unit_sla_season.                     |                  2 | NO            | int            |
| vw_unit_sla_season_last_id    | effective_start_adj          |                      |                  3 | NO            | date           |
| vw_unit_sla_season_last_id    | row_rank                     | For each unit_id where effective = 1 in tbl_unit_sla_season, the rank of that record ordered by the effective_start_adj date.                     |                  4 | YES           | bigint         |
| vw_unit_sla_season_last_id    | n                            | The count of records for each unit_id where effective = 1 in tbl_unit_sla_season.                     |                  5 | YES           | int            |
| vw_delayed_change_request     | change_request_id            | The unique id assigned to a specific change request.                     |                  1 | NO            | int            |
| vw_delayed_change_request     | unit_id                      | The unique identifier that represents an administrative geographic entity created for operational purposes that generally follows visible and identifiable features, such as man-made [fence or highway] or natural [cliff or water] physical features.                     |                  2 | NO            | nvarchar(30)   |
| vw_delayed_change_request     | sla_code                     | A numeric value assigned to each unique combination of sla_id that is assigned to a unit.                      |                  3 | NO            | int            |
| vw_delayed_change_request     | season_id                    | The unique id assigned to a specific season.                     |                  4 | NO            | int            |
| vw_delayed_change_request     | effective_start              |                      |                  5 | NO            | date           |
| vw_delayed_change_request     | effective_start_adj          |                      |                  6 | YES           | date           |
| vw_delayed_change_request     | change_request_justification | The written justification as to why a season_id or sla_code needs to be changed for a specific unit_id.                      |                  7 | NO            | nvarchar(2000) |
| vw_delayed_change_request     | change_request_comments      | The written comments explaining the approval or rejection of a specific change request.                     |                  8 | YES           | nvarchar(2000) |
| vw_delayed_change_request     | sla_change_status            | The unique id that corresponds to a change status.                     |                  9 | NO            | int            |
| tbl_ref_sla                   | sla_id                       | The alphanumeric, human-readable value for the SLA that is understood by the business owners.                     |                  1 | NO            | nvarchar(1)    |
| tbl_ref_sla                   | sla_desc                     |                      |                  2 | YES           | nvarchar(128)  |
| tbl_ref_sla                   | sla_min_days                 | The minimum number of days required to meet the given sla_id.                     |                  3 | YES           | int            |
| tbl_ref_sla                   | sla_max_days                 | The maximum number of days required to meet the given sla_id.                     |                  4 | YES           | int            |
| tbl_ref_sla_change_status     | sla_change_status            | The unique id that corresponds to a change status.                      |                  1 | NO            | int            |
| tbl_ref_sla_change_status     | sla_change_status_desc       | The description of a change status.                     |                  2 | YES           | nvarchar(128)  |
| tbl_ref_sla_season_category   | date_category_id             | The unique id representing a date category.                     |                  1 | NO            | int            |
| tbl_ref_sla_season_category   | date_category_desc           | The description of a date category (ex. in-season or off-season).                      |                  2 | YES           | nvarchar(30)   |
| tbl_ref_sla_season_date_type  | date_type_id                 | The unique id representing a date type.                     |                  1 | NO            | int            |
| tbl_ref_sla_season_date_type  | date_category_id             | The unique id representing a date category.                       |                  2 | YES           | int            |
| tbl_ref_sla_season_date_type  | date_type_desc               | The description of a date type (ex. off-season start or off-season end).                     |                  3 | YES           | nvarchar(30)   |
| tbl_ref_sla_season_day_name   | day_name_num                 | The numeric value indicating a days rank within a week (ex. Sunday = 1; Saturday = 7).                     |                  1 | NO            | int            |
| tbl_ref_sla_season_day_name   | day_name_desc                | The name of the day within a week.                     |                  2 | NO            | nvarchar(9)    |
| tbl_ref_sla_season_day_name   | ndays_sunday                 | The number of days added to the day_name_desc to reach Sunday.                     |                  3 | NO            | int            |
| tbl_ref_sla_season_day_name   | ndays_saturday               | The number of days added to the day_name_desc to reach Saturday.                      |                  4 | NO            | int            |
| tbl_ref_sla_season_day_rank   | day_rank_id                  | The numeric representation of a day of the week relative to the number of times that the day occurs within a given month and year. Example: Monday, October 19th of 2020 is the third Monday of October in the year 2020; the day rank in this example is 3.                     |                  1 | NO            | nvarchar(5)    |
| tbl_ref_sla_season_day_rank   | day_rank_desc                | The translation of the day_rank_id into a human-readable format.                     |                  2 | YES           | nvarchar(128)  |
| tbl_ref_sla_season_month_name | month_name_num               | The numeric representation of a month within a year.                     |                  1 | NO            | int            |
| tbl_ref_sla_season_month_name | month_name_desc              | The name of the month.                     |                  2 | NO            | nvarchar(9)    |
| tbl_ref_sla_season_month_name | month_max_days               | The maximum number of days within a month (note: Feb. is limited to 28 days).                     |                  3 | NO            | int            |
| tbl_ref_calendar              | ref_date                     | A date value formatted as yyyy-mm-dd.                     |                  1 | NO            | date           |
| tbl_ref_calendar              | ref_year                     | The year part of the ref_date.                     |                  2 | YES           | int            |
| tbl_ref_calendar              | month_name_desc              | The month name of the ref_date.                      |                  3 | YES           | nvarchar(30)   |
| tbl_ref_calendar              | day_number                   | The day part of the ref_date.                     |                  4 | YES           | int            |
| tbl_ref_calendar              | day_name_desc                | The name of the day within a week.                      |                  5 | YES           | nvarchar(30)   |
| tbl_ref_calendar              | day_rank_id                  | The numeric representation of a day of the week relative to the number of times that the day occurs within a given month and year. Example: Monday, October 19th of 2020 is the third Monday of October in the year 2020; the day rank in this example is 3.                     |                  6 | YES           | nvarchar(5)    |
| tbl_ref_unit                  | unit_id                      | The unique identifier that represents an administrative geographic entity created for operational purposes that generally follows visible and identifiable features, such as man-made [fence or highway] or natural [cliff or water] physical features.                     |                  1 | NO            | nvarchar(30)   |
| tbl_ref_unit                  | unit_desc                    | The name of the unit.                     |                  2 | YES           | nvarchar(80)   |
| tbl_ref_unit                  | unit_class                   | The type of unit.                     |                  3 | YES           | nvarchar(8)    |
| tbl_ref_unit                  | unit_mrc                     | The Parks district in which the unit is located.                     |                  4 | YES           | nvarchar(15)   |
| tbl_ref_unit                  | unit_status                  | The status of the unit.                     |                  5 | YES           | nvarchar(4)    |
| tbl_ref_unit                  | gisobjid                     | The unique identifier that links the unit to GIS.                     |                  6 | YES           | numeric(38,0)  |
| tbl_ref_unit                  | unit_commiss                 | The date the unit was acquired or created by Parks.                     |                  7 | YES           | datetime       |
| tbl_ref_unit                  | unit_updated                 | The date the record was last updated.                     |                  8 | YES           | datetime       |
| tbl_ref_unit                  | unit_withdraw                | The date the unit went out of service.                    |                  9 | YES           | datetime       |
| tbl_sla_season                | season_id                    | The unique id assigned to a specific season.                      |                  1 | NO            | int            |
| tbl_sla_season                | season_desc                  | Description of a season_id.                     |                  2 | YES           | nvarchar(128)  |
| tbl_sla_season                | year_round                   | A season that runs throughout the entire calendar year and does not allow for variability in the SLAs.                     |                  3 | NO            | bit            |
| tbl_sla_season                | effective                    | Indicates whether or not the season is currently authorized to be assigned.                     |                  4 | NO            | bit            |
| tbl_sla_season                | effective_start              | The date on which the season is approved to start.                     |                  5 | NO            | date           |
| tbl_sla_season                | effective_start_adj          | The Sunday on or following the effective_start date of the season. This is the date on which the season became effective.                     |                  6 | YES           | date           |
| tbl_sla_season                | effective_end                | The date on which the season is approved to end.                     |                  7 | YES           | date           |
| tbl_sla_season                | effective_end_adj            | The Saturday on or following the effective_end date of the season. This is the date on which the season stops being effective.                     |                  8 | YES           | date           |
| tbl_sla_season                | created_date_utc             |                      |                  9 | YES           | datetime       |
| tbl_sla_season                | updated_date_utc             |                      |                 10 | YES           | datetime       |
| tbl_ref_sla_season_definition | season_date_ref_id           |                      |                  1 | NO            | int            |
| tbl_ref_sla_season_definition | season_id                    | The unique id assigned to a specific season.                      |                  2 | YES           | int            |
| tbl_ref_sla_season_definition | date_ref_fixed               |                      |                  3 | NO            | bit            |
| tbl_ref_sla_season_definition | month_name_desc              | The name of the month.                     |                  4 | NO            | nvarchar(9)    |
| tbl_ref_sla_season_definition | date_ref_day_number          |                      |                  5 | YES           | int            |
| tbl_ref_sla_season_definition | day_name_desc                | The name of the day within a week.                      |                  6 | YES           | nvarchar(9)    |
| tbl_ref_sla_season_definition | day_rank_id                  | The numeric representation of a day of the week relative to the number of times that the day occurs within a given month and year. Example: Monday, October 19th of 2020 is the third Monday of October in the year 2020; the day rank in this example is 3.                     |                  7 | YES           | nvarchar(5)    |
| tbl_ref_sla_season_definition | date_type_id                 |                      |                  8 | YES           | int            |
| tbl_ref_sla_code              | sla_code                     | A numeric value assigned to each unique combination of sla_id that is assigned to a unit.                      |                  1 | NO            | int            |
| tbl_ref_sla_translation       | sla_trans_id                 |                      |                  1 | NO            | int            |
| tbl_ref_sla_translation       | sla_id                       | The alphanumeric, human-readable value for the SLA that is understood by the business owners.                     |                  2 | NO            | nvarchar(1)    |
| tbl_ref_sla_translation       | date_category_id             | The unique id representing a date category.                     |                  3 | NO            | int            |
| tbl_ref_sla_translation       | sla_code                     | A numeric value assigned to each unique combination of sla_id that is assigned to a unit.                      |                  4 | NO            | int            |
| tbl_change_request            | change_request_id            | The unique id assigned to a specific change request.                     |                  1 | NO            | int            |
| tbl_change_request            | unit_id                      | The unique identifier that represents an administrative geographic entity created for operational purposes that generally follows visible and identifiable features, such as man-made [fence or highway] or natural [cliff or water] physical features.                     |                  2 | NO            | nvarchar(30)   |
| tbl_change_request            | sla_code                     | A numeric value assigned to each unique combination of sla_id that is assigned to a unit.                      |                  3 | NO            | int            |
| tbl_change_request            | season_id                    | The unique id assigned to a specific season.                      |                  4 | NO            | int            |
| tbl_change_request            | effective_start              |                      |                  5 | NO            | date           |
| tbl_change_request            | effective_start_adj          |                      |                  6 | YES           | date           |
| tbl_change_request            | change_request_justification | The written justification as to why a season_id or sla_code needs to be changed for a specific unit_id.                      |                  7 | NO            | nvarchar(2000) |
| tbl_change_request            | change_request_comments      | The written comments explaining the approval or rejection of a specific change request.                     |                  8 | YES           | nvarchar(2000) |
| tbl_change_request            | sla_change_status            | The unique id that corresponds to a change status.                     |                  9 | NO            | int            |
| tbl_change_request_status     | change_request_status_id     |                      |                  1 | NO            | int            |
| tbl_change_request_status     | change_request_id            | The unique id assigned to a specific change request.                     |                  2 | YES           | int            |
| tbl_change_request_status     | sla_change_status            | The unique id that corresponds to a change status.                     |                  3 | YES           | int            |
| tbl_change_request_status     | created_date_utc             |                      |                  4 | YES           | datetime       |
| tbl_change_request_status     | created_user                 |                      |                  5 | NO            | nvarchar(7)    |
| tbl_sla_season_date           | season_date_id               |                      |                  1 | NO            | int            |
| tbl_sla_season_date           | season_id                    | The unique id assigned to a specific season.                      |                  2 | YES           | int            |
| tbl_sla_season_date           | effective_start              |                      |                  3 | NO            | date           |
| tbl_sla_season_date           | effective_start_adj          |                      |                  4 | YES           | date           |
| tbl_sla_season_date           | effective_end                |                      |                  5 | NO            | date           |
| tbl_sla_season_date           | effective_end_adj            |                      |                  6 | YES           | date           |
| tbl_sla_season_date           | date_category_id             | The unique id representing a date category.                     |                  7 | YES           | int            |
| tbl_unit_sla_season           | sla_season_id                |                      |                  1 | NO            | int            |
| tbl_unit_sla_season           | unit_id                      | The unique identifier that represents an administrative geographic entity created for operational purposes that generally follows visible and identifiable features, such as man-made [fence or highway] or natural [cliff or water] physical features.                     |                  2 | NO            | nvarchar(30)   |
| tbl_unit_sla_season           | sla_code                     | A numeric value assigned to each unique combination of sla_id that is assigned to a unit.                      |                  3 | NO            | int            |
| tbl_unit_sla_season           | season_id                    | The unique id assigned to a specific season.                      |                  4 | NO            | int            |
| tbl_unit_sla_season           | effective                    | Indicates whether or not the sla_code and season_id assigned to a unit_id are effective as of current date.                       |                  5 | NO            | bit            |
| tbl_unit_sla_season           | effective_start_adj          |                      |                  6 | NO            | date           |
| tbl_unit_sla_season           | effective_end_adj            |                      |                  7 | YES           | date           |
| tbl_unit_sla_season           | change_request_id            | The unique id assigned to a specific change request.                     |                  8 | YES           | int            |
| tbl_unit_sla_season           | created_date_utc             |                      |                  9 | YES           | datetime       |
| tbl_unit_sla_season           | updated_date_utc             |                      |                 10 | YES           | datetime       |
| tbl_sla_season_change         | season_change_id             |                      |                  1 | NO            | int            |
| tbl_sla_season_change         | old_season_id                |                      |                  2 | NO            | int            |
| tbl_sla_season_change         | new_season_id                |                      |                  3 | NO            | int            |