# Tables
tbl_[ref]_<logical_name>

The data in SQL tables can typically be divided up into two different categories: data and reference. A reference table is one that contains values 

# Views
vw_[ref]_<logical_name>

# Stored Procedures
sp_[dml_type]_<table_object>_[purpose]

# User-Defined Functions
fn_<logical_name>

# Triggers
trg_<dml_type>_<table_object>

A trigger always fires after one or more data manipulation language (DML) events occur. These events include an insert, update or delete. The trigger must always reference an existing table object.

trg - Indicates that this object is a trigger.

dml_type - Indicates which DML events fire the trigger. i = insert, u = update, d = delete.

table_object - Indicates that the trigger is activated by a DML event on this table object.

