### PostgreSQL: Display results vertically
```
productions=# \x on
Expanded display is on.
productions=# select * from mail_tracking_value  limit 1 ;
-[ RECORD 1 ]------+---------------------------
id                 | 1
create_date        | 2016-11-09 02:37:03.303903
field_desc         | Active
old_value_monetary | 
new_value_text     | 
write_uid          | 1
field_type         | boolean
old_value_datetime | 
field              | active
new_value_datetime | 
new_value_integer  | 1
create_uid         | 1
new_value_monetary | 
old_value_text     | 
write_date         | 2016-11-09 02:37:03.303903
mail_message_id    | 7
new_value_char     | 
old_value_char     | 
new_value_float    | 
old_value_float    | 
old_value_integer  | 0
productions=#
```

### PostgreSQL DESCRIBE TABLE
Issue the command \d table_name or \d+ table_name to find the information on columns of a table.
 