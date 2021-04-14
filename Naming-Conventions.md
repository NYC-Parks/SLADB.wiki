# Tables
tbl_[ref]_<logical_name>

The data in SQL tables can typically be divided up into two different categories: data and reference.

tbl - Indicates that this object is a table.

ref - Indicates that the table is used for reference purposes. In other words, it’s likely used to enforce foreign key constraints between other table objects. It also allows for better database management because descriptions and other redundant information can be managed in a single table object. The absence of a ref identifies the table as one that contains data.

logical_name - The name of the table object should be meaningful and/or logical. For example, a table storing sales data should be named tbl_sales or tbl_sales_info rather than tbl_table1.

# Views
vw_[ref]_<logical_name>

vw - Indicates that this object is a view.

ref - Indicates that the view is used for reference purposes. The absence of a ref identifies the table as one that contains data.

logical_name - The name of the view object should be meaningful and/or logical. For example, a view showing historic sales data should be named vw_sales or vw_sales_historic rather than vw_view1.

# Stored Procedures
usp_[dml_events]\_<table_object>

OR

usp_[purpose]

usp - Indicates that this object is a user stored procedure.

dml_events - Indicates the relevant DML events associated with this stored procedure. i = insert, u = update, d = delete, m = merge. More than one DML event could be apply to given stored procedure.

table_object - Indicates that the stored procedure performs a DML event on this table object.

purpose - A descriptive name that indicates the purpose of the stored procedure if it is associated with DML events on several tables or that naming convention doesn’t make sense. An example might be sp_replace_nulls which indicates that this stored procedure replaces null values with some other value. 

# User-Defined Functions
fn_<logical_name>

fn - Indicates that this object is a function.

logical_name - The name of the function object should be meaningful and/or logical. For example, a function that converts the format of a date should be named fn_dateformat rather than fn_function1.

# Triggers
trg_\<timing><dml_events>\_<table_object>

OR

trg_\<timing><dml_events>_\<purpose>

A trigger always fires after one or more data manipulation language (DML) events occur. These events include an insert, update or delete. The trigger must always reference an existing table object.

trg - Indicates that this object is a trigger.

timing - Indicates when the trigger is fired in relation to the subsequent DML event. f = for, i = instead of, a = after.

dml_events - Indicates the relevant DML events that fire this trigger. i = insert, u = update, d = delete. A trigger can be fired by one or more DML events.

table_object - Indicates the name of the table object that fires the trigger.

purpose - A descriptive name that indicates the purpose of the trigger if it is associated with DML events on several tables or that naming convention doesn’t make sense. An example might be trg_i_replace_nulls which indicates that this insert trigger replaces null values with some other value. 
