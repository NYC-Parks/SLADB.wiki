In the event that the job failed or one or more stored procedures/triggers encountered an issue, one or more records could become stuck in SLADB. 
These "stuck" records would be those that have been approved (sla_change_status = 2) in the tbl_change_request table, but were not sent into the tbl_unit_sla_season table or they are going to be sent again. The scenarios are as follows:

1.

2. 


## Scenario 1: Disable Triggers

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


## Scenario 2: Disable Constraints

##