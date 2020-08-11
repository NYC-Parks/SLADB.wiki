**vw_day_rank_dropdown** - 

**vw_pending_change_request** - This view is intended to show outstanding change requests to Chiefs, Borough Analysts, and COO. Outstanding change requests mean that they have a status of '1' (submitted) in tbl_change_request_status but no other corresponding records for that given change_request_id.

**vw_ref_sla_season_definition** - 

**vw_sla_code_pivot** - This view translates the numeric SLA codes into a human-readable format and indicates whether an SLA is year-round. 

**vw_sla_historic** - This view shows all historic SLA assignments for every unit with effective_start and effective_end dates.

**vw_unit_sla_season_last_id** - This view was created specifically for use by trg_i_tbl_unit_sla_season in order to identify effective records for units that were recently approved for a new SLA or season. 

**vw_unit_sla_season_unassigned** - This view shows all units that are not currently assigned an SLA (ie. A, B, C, N) and season.