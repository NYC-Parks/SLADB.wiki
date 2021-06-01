In the event that the **job or a step within the job failed** or one or more stored procedures/triggers encountered an issue, one or more records could become stuck in SLADB.

These "stuck" records would be those that have been approved (sla_change_status = 2) in the tbl_change_request table, but were not sent into the tbl_unit_sla_season table or they are going to be sent again. The scenarios are as follows:

1. The record in tbl_change_request table had it's effective_start_adj date updated via usp_u_tbl_change_request (lines 61 to 68) table after already having been pushed into the tbl_unit_sla_season table. In this circumstance, the usp_i_tbl_unit_sla_season is finding records that are duplicate except for the effective_start_adj date column. It is attempting to insert these duplicate records into tbl_unit_sla_season and because the record had the effective_start_adj date updated in the tbl_change_request table, it is attempting to update and set the effective_end_adj date of the other record that violates the ck_unit_effective_dates check constraint in tbl_unit_sla_season. In this scenario, records cannot be inserted into the tbl_change_request, tbl_change_request_status or tbl_unit_sla_season tables because of the cascading impacts of the check constraint violation.

2. An approved (sla_change_status = 2) change request record exists in tbl_change_request, it is past the effective_start_adj date for the change request and the change_request_id of the record doesn't exist in the tbl_unit_sla_season table. This record cannot be inserted into the tbl_unit_sla_season table because it would violate the ck_unit_effective_dates check constraint. Like scenario 1, records cannot be inserted into the tbl_change_request, tbl_change_request_status or tbl_unit_sla_season tables because of the cascading impacts of the check constraint violation.


## Scenario 1 Resolution: Disable Triggers

```
use sladb
go

disable trigger dbo.trg_fu_tbl_change_request on sladb.dbo.tbl_change_request

begin transaction

       update sladb.dbo.tbl_change_request

              set effective_start_adj = 'YYYY-MM-DD'

              where change_request_id in(nnnnn, mmmmm, ppppp)

commit;

enable trigger dbo.trg_fu_tbl_change_request on sladb.dbo.tbl_change_request
```


## Scenario 2 Resolution: Disable Constraints

```
/*Disable the check constraint preventing retroactive inserts*/
alter table sladb.dbo.tbl_change_request
    nocheck constraint ck_change_request_effective_start

 
/*Retroactively insert the records that have already been approved, but passed the effective_start_adj date*/
exec sladb.dbo.sp_i_tbl_unit_sla_season

 

/*Enable the check constraint without checking records that were inserted since it was disabled.*/
alter table sladb.dbo.tbl_change_request
    check constraint ck_change_request_effective_start;
```