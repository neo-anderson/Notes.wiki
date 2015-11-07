Check multiple columns IS NOT NULL  
http://stackoverflow.com/questions/8596004/oracle-sql-syntax-check-multiple-columns-for-is-not-null  
With De Morgan's law:  
NOT (A OR B) = (NOT A) AND (NOT B)  
```sql
NOT (
weight IS NULL OR
weight_unit IS NULL OR
length IS NULL OR
width IS NULL OR
height IS NULL OR
dimensional_unit IS NULL 
)
```