# Tables
tbl_[ref]_<logical_name>

The data in SQL tables can typically be divided up into two different categories: data and reference.

tbl - Indicates that this object is a tbl.

ref - Indicates that the table is used for reference purposes. In other words, it’s likely used to enforce foreign key constraints between other table objects. It also allows for better database management because descriptions and other redundant information can be managed in a single table object. The absence of a ref identifies the table as one that contains data.

logical_name - The name of the table object should be meaningful and/or logical. For example, a table storing sales data should probably be named tbl_sales or tbl_sales_info rather than tbl_table1.

# Views
vw_[ref]_<logical_name>

# Stored Procedures
sp_[dml_type]_<table_object>
OR
sp_[purpose]

sp - Indicates that this object is a stored procedure.

dml_type - Indicates the relevant DML events associated with this stored procedure. i = insert, u = update, d = delete, m = merge.

table_object - Indicates that the stored procedure performs a DML event on this table object.

purpose - A descriptive name that indicates the purpose of the stored procedure if it is associated with DML events on several tables or that naming convention doesn’t make sense. An example might be sp_replace_nulls which indicates that this stored procedure replaces null values. 

# User-Defined Functions
fn_<logical_name>

# Triggers
trg_<dml_type>_<table_object>

A trigger always fires after one or more data manipulation language (DML) events occur. These events include an insert, update or delete. The trigger must always reference an existing table object.

trg - Indicates that this object is a trigger.

dml_type - Indicates which DML events fire the trigger. i = insert, u = update, d = delete, m = merge.

table_object - Indicates that the trigger is activated by a DML event on this table object.

