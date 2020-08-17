## Change Request
- As a Borough Analyst or Chief I would like to have the ability to add, remove or modify the Service Level Agreement and/or season values for all units within my Borough. This will allow us to request changes if and when the circumstances and track the progress of our request.

- As the Chief Operating Officer or Citywide Admin I would like to have the ability to review, approve or deny SLA and/or season change requests for units that have appropriate documentation so that I can make an informed decision. I would also like to be notified and reminded by email that a new request has been submitted. I would like this functionality so that I can more effectively manage SLA and seasons across all NYC Parks’ units.

Tables Affected:
- tbl_change_request: DAN TO ADD DETAILS
- tbl_change_request_status: DAN TO ADD DETAILS

https://trello.com/c/gEQlMxOH/195-sla-or-season-change-request-related-to-sladb

## New or Updated Seasons

- As the COO Admin, I want to be able to add new and/or remove existing seasons so that I can group NYC Parks units based on their expected usage. I also want to be able to reassign in bulk units from a season that is being removed to a new season to remove the need to manually reassign each unit.

Tables Affected:
- tbl_sla_season
- tbl_ref_sla_season_definition
- tbl_sla_season_date
- tbl_sla_season_change

## Seasonal SLAs

- As COO and a Borough Chief I want the service level agreement (SLA) for certain parks to change according to the season so that parks are held to different cleaning standards based on the expected usage of the park. For example, beach properties should have expectation that they are cleaned daily during the high-usage summer season, and less frequently during the winter season.

- As the SLA data steward I want the sites with seasonal SLAs to automatically change at the start and end of the season so that I do not have to manually update each property.

## Historical SLAs

- As M&O senior staff (Chief, DCO) or Supervisor I want to be held accountable to the SLA so that my work accurately reflects the expectation for a site at a particular point in time.

- As an Analyst I want to be able to easily track historic trends that accurately reflect the SLA for a site at a particular point in time.
