schema | options | NULL | NULL | NULL
--- | ----| ---- | ----- | -----
search | count | my number | NULL | NULL
searchres | count | NULL | NULL | NULL
get | target number | NULL | NULL| NULL
getres | success or fail | light | temper | window
put | light | temper | window| NULL
---------

##json type  (Webserver to Root)
-------
schema | message |
-----|-----|
prevenmode | %d ( prevention mode value(0 or 1))
time | %d/%d, (roomnumber, set value) 
light |%d/%d, (roomnumber, set value) 
temper |%d/%d, (roomnumber, set value) 
window |%d/%d, (roomnumber, set value) 

{ "schema" : "messgae"}
 