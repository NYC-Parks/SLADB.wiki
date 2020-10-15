- Add some context here
- Rethink the naming conventions of the diagrams so they provide more information about the process (add another column to the table with sequence of events)


| Procedure or Triggers | Diagram Link |
|-----------------------|--------------|
|Overall Diagram, most stored procedures and triggers |[Overall Diagram](https://github.com/NYCParks-data/SLADB/blob/master/images/overall_process.png)|
|<ul><li>trg_ai_tbl_sla_season</li><li>trg_ai_tbl_sla_season_change</li><li>trg_ii_tbl_ref_season_definition</li><li>sp_u_tbl_sla_season</li></ul>|[Diagram 1](https://github.com/NYCParks-data/SLADB/blob/master/images/diagram1.png)|
|<ul><li>trg_fu_tbl_sla_season</li><li>sp_u_tbl_sla_season</li><li>sp_m_tbl_sla_season_date</li><li>sp_u_tbl_unit_sla_season</li><li>trg_fu_tbl_unit_sla_season</li></ul>|[Diagram 2](https://github.com/NYCParks-data/SLADB/blob/master/images/diagram2.png)|
|<ul><li>sp_m_tbl_sla_season_date</li></ul>|[Diagram 3](https://github.com/NYCParks-data/SLADB/blob/master/images/diagram3.png)|
|<ul><li>sp_m_tbl_ref_unit</li><li>trg_au_tbl_ref_unit</li><li>sp_u_tbl_unit_sla_season</li><li>trg_fu_tbl_unit_sla_season</li></ul>|[Diagram 4](https://github.com/NYCParks-data/SLADB/blob/master/images/diagram4.png)|
|<ul><li>trg_ai_tbl_ref_sla</li></ul>|[Diagram 5](https://github.com/NYCParks-data/SLADB/blob/master/images/diagram5.png)|
|<ul><li>sp_i_tbl_ref_calendar</li><li>trg_ai_tbl_ref_calendar</li></ul>|[Diagram 6](https://github.com/NYCParks-data/SLADB/blob/master/images/diagram6.png)|
|<ul><li>trg_ii_tbl_change_request</li><li>trg_ai_tbl_change_request</li><li>trg_fu_tbl_change_request</li><li>sp_u_tbl_change_request</li><li>trg_ai_tbl_change_request_status</li><li>sp_i_tbl_unit_sla_season</li><li>trg_ai_tbl_unit_sla_season</li></ul>|[Diagram 7](https://github.com/NYCParks-data/SLADB/blob/master/images/diagram7.png)|