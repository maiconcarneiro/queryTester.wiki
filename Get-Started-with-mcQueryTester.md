# mcQueryTester
###### By Maicon Carneiro (dibiei.blog)
### What is that ?
The mcQueryTester is an Free SQL Stress Test tool that can run the same SQL statement how many times you want using concurrent/parallel connections in Oracle Database.

This is an Java application and can be used in MacOS, Linux and Windows systems. No JDBC driver is required as it already included in the package.

The tool is intended to be used by Database Administrators via command line. You just need  to have a Java installed in your machine or database server, no additional installation or configuration is required.

When executed, the tool will generate a output like this:
```
$ java -jar mcQueryTester.jar --config=select.cfg --threads=100 --numExecs=100

Enter a password for usr_test user:


mcQueryTester - A Free Oracle SQL Stress Test Tool


==========================================================================================
Configuration file..........: select.cfg
# of connections............: 100
# of execs per connection...: 100
# of Total executions.......: 10000
SQL Query Script File ......: myselect.sql
SQL Query Binds File .......:
Session Compute Metrics.....: yes
Session Metrics Filter......:
Session Parameters File.....:
Session Translation Profile.:
Session Action ID...........: 6a6fb1bdd7a03d7e28d853c90012cbf4
==========================================================================================

Testing database connection...
Execution is in progress. Please wait ...
Completed.

------------------------------------------------------------------------------------------
Elapsed time: 1.99 (sec)
------------------------------------------------------------------------------------------

                          Computed Session Metrics (V$MYSTAT)
------------------------------------------------------------------------------------------
          Value Diff : Metric Name
------------------------------------------------------------------------------------------
                   2 : CCursor + sql area evicted
                  47 : CPU used by this session
                  47 : CPU used when call started
                  68 : DB time
              10,857 : Requests to/from client
              10,657 : SQL*Net roundtrips to/from client
             135,099 : bytes received via SQL*Net from client
           1,129,749 : bytes sent via SQL*Net to client
              10,100 : calls to get snapshot scn: kcmgss
                 200 : calls to kcmgcs
             782,310 : cumulative DB time in requests
              10,100 : execute count
              10,878 : non-idle wait count
                   1 : non-idle wait time
                 200 : opened cursors cumulative
                 100 : opened cursors current
                 200 : parse count (total)
                 100 : process last non-idle time
                 100 : session cursor cache count
             131,072 : session pga memory max
             523,760 : session uga memory
             258,072 : session uga memory max
                 100 : sorts (memory)
               6,017 : sorts (rows)
                   3 : sql area evicted
              10,757 : user calls
                 220 : workarea executions - optimal
------------------------------------------------------------------------------------------
```
## A) Get started
#### 1) Download the tool from Dibiei blog repository:
``` shell
mkdir ~/mcQueryTester
cd  ~/mcQueryTester
wget "https://github.com/maiconcarneiro/blog-dibiei/blob/main/mcQueryTester.jar"
```

#### 2) Create a script file with SQL to be executed
###### Example: my_select.sql
``` sql
SELECT SYSDATE FROM DUAL;
```

#### 3) Create a configuration file
###### Example using the helper command line:
``` shell
 java -jar mcQueryTester --create_sample_config
```

#### 4) Update the configuration file
###### Example of sample_config.cfg with minimal required parameters:
``` conf
db.url=cluster01-scan.dibiei.com:1521/racdb_short.dibiei.com
db.user=usr_test
sql.query=my_select.sql
```

#### 5) Execute the mcQueryTester
###### Example using sample_config.cfg:
``` bash
java -jar mcQueryTester.jar --config=sample_config.cfg
```

## B) SQL with Bind Variables
To work with BIND variables, you need to create an additional file with the bind values using positional format.

#### 1) Create a script file with the SQL using Bind variables.
###### Example: sql/insertMyTable.sql
``` sql
INSERT INTO usr_test.my_table (
    id, column1, column2, column3, column4, column5, column6, column7, column8, column9, column10
) VALUES (
    usr_test.my_table_seq.NEXTVAL, :1, :2, :3, :4, :5, :6, :7, :8, :9, RPAD('X', 4000, 'X')
```

#### 2) Create a second file with bind mapping using :POSITION=VALUE format.
##### The variables must be listed in the same order as they appear in SQL_TEXT
###### Example: sql/insertMyTable.bind
``` sql
:1='Value1'
:2='Value2'
:3='Value3'
:4='Value4'
:5='Value5'
:6='Value6'
:7='Value7'
:8='Value8'
:9='Value9'
```

#### 3) Update the configuration file with sql.binds property
###### Example: inserts.cfg
``` shell
db.url=cluster01-scan.dibiei.com:1521/racdb_short.dibiei.com
db.user=usr_test
sql.query=sql/insertMyTable.sql
sql.binds=sql/insertMyTable.bind
```

#### 3) Execute the he mcQueryTester using configuration file inserts.cfg

```
java -jar mcQueryTester.jar --config=inserts.cfg
```

## C) Workload Control
You can control the workload as a number of concurrent connections and number of executions per connection.
You can also control the fetch size when executing query that return data from the database.
All parameters are optional and the default value is 1.

### Controling the number of executions and concurrency

#### 1) Using properties in configuration file:
Supported properties the govern the number of execution & concurrent threads.

- All the properties are optional and are overridden by the equivalent command line parameter.
``` conf
run.executions=500
run.threads=10
run.execsPerThread=50
```

#### 2) Examples using command line:

c1) Run the query 500 times with 10 concurrent threads/connections (will result in 50 executions per thread):
``` bash
--executions=500 --threads=10
```

c2) Run the query 500 times with 25 executions per thread (will result in 20 concurrent threads):
``` bash
--executions=500 --execsPerThread=25
```

c3) Start 50 concurrent threads with 100 executions per thread (will result a total of 5.000 executions):
``` bash
--threads=50 --execsPerThread=100
```

### Rules of precedence

- When --executions is used with --threads, the --execsPerThread value will be derived automatically (executions/threads).
- When --executions is used with --execsPerThread, the --threads value will be derived automatically (executions/execsPerThread).
- When --threads and --execsPerThread are used together, the --executions will be ignored.
- If the value of execsPerThread cannot be divided equally between all the threads, the first thread will assume the additional executions to complete the task.



### Controlling the Fetch Size
When testing an SELECT statement, you can change the default Fetch Size (10) used by the tool.

This option is helpfully to demonstrate the impact of tuning this attribute for batch routines that select and return a high number of rows.

Using property file:
```
run.fetch_size=200
```

Using command line:
```
--fetchSize=200
```

###### TIP: When testing the fetch size parameter, enable Session Metrics and look for '%client%' metrics ;)


### Control Reuse of Database Connection
By default, the tool will open one connection per thread. 

Example, considering the previous example with 500 executions and 10 threads, the tool will open 10 database connections and execute the query 50 times within each connection.

You can change this to reproduce a very bad behavior of some applications that open and close one connection for every SQL execution.

``` shell
--reuseConnection=no
```

With this parameter, for the previous example, the tool will open and close a total of 500 connections (one per SQL execution).

However, note that only 50 connections should be opened at same time, as the number of concurrent threads is 50.

If you want to reproduce the worst scenario, you can do something like this:
``` shell
---threads=500 --execsPerThread=1 --reuseConnection=no
```

This example will result in 500 connections being opened at the same time (or trying)


## D) Session Control
You can use a file with custom 'ALTER SESSION' statements.

#### 1) Create a .sql file with your own ALTER SESSION:
###### Example: my_alter_sessions1.sql
``` sql
alter session set statistics_level=ALL;
alter session set cell_offload_plan_display=NEVER;
alter session set optimizer_index_caching=100;
alter session set optimizer_index_cost_adj=5;
```

#### 2) Then update the configuration file with this property:
``` conf
session.parameters_file=my_alter_sessions1.sql
```

## E) Getting Execution Metrics
The tool can capture the BEGIN and END values from views V$MYSTAT, GV$SQL and compute the DELTA values automatically.


### 1) Session Metrics (V$MYSTAT)
For concurrent sessions, the values from V$MYSTAT will be summarized from all sessions and presented as an global aggregated value.

#### 1.1) Enable or disable the session metrics capture:
You can specify yes or true value to enable this feature. To disable it, you can use no or false value.
``` conf
session.compute_metrics=yes
```

You can also use command line parameter to enable this:
``` bash
--sessionMetrics=yes
```

#### 1.2) Filtering the metrics names
If you are interested in specific metrics, then you can use any SQL where expression to apply your own filters:
###### Using like:
``` conf
session.metrics_filter="name like 'cell%'"
```
###### Using =:
``` conf
session.metrics_filter="name = 'cell physical IO bytes eligible for smart IOs'"
```

Additionally, you can combine multiple filter using AND / OR expressions.
##### NOTE: When you specify a custom filter, the output will include all metrics that corresponds to your filter. Otherwise, the output will include all metrics where Delta value is greater than zero.

### 3) SQL Metrics (GV$SQL):
This option will preview the SQL_ID for the SQL_TEXT using Oracle SQL Translation feature (supported with 12c+).

Using this SQL_ID, the tool will collect metrics from GV$SQL at the BEGIN and the END of test, and then calculate the DELTA values.

#### 3.1) Enabling SQL metrics capture
Using property file:
``` conf
sql.compute_metrics=yes
```
Using command line:
``` bash
--sqlMetrics=yes
```

#### 3.2) Showing Only Metrics with Value 
You can restrict the result to output only metrics with value greater than 0 (zero):
``` bash
--sqlMetrics=with_value
```

## F) Enabling Oracle SQL Translation Framework
You can enable the SQL Translation feature in the mcQueryTester sessions by specifying an profile name in --translationProfileName.

##### Example:
``` shell
java -jar mcQueryTester.jar --config=example.cfg --translationProfileName=USR_TEST.MY_PROFILE1
```

## G) Finding sessions of mcQueryTester in the target Database
All sessions opened in the Database is identified with MODULE='mcQueryTester'

Also the sessions that execute the SQL query is identified with the "Session Action ID" value in ACTION column of GV$SESSION view.

### Example
The output should contain the Session Action ID like this:
``` 
Session Action ID...........: 731e96a012c456023e76229132b424c0
```

So you can use this information to query GV$SESSION and GV$SQL views:
##### Find my SQL_ID by using the ACTION:
``` sql
SELECT SQL_ID, PLAN_HASH_VALUE 
FROM GV$SQL 
WHERE ACTION='731e96a012c456023e76229132b424c0';
```
##### Find my sessions by using the ACTION:
``` sql
SELECT INST_ID, SID, PREV_SQL_ID, STATUS, EVENT 
FROM GV$SESSION 
WHERE ACTION='731e96a012c456023e76229132b424c0';
```
##### Find my sessions by using the MODULE:
``` sql
SELECT INST_ID, SID, PREV_SQL_ID, STATUS, EVENT 
FROM GV$SESSION 
WHERE MODULE='mcQueryTester';
```

## H) Advanced TNS & JDBC Options
This tool is developed with Oracle JDBC (OJDBC) Driver.
By default, the driver will follow the same rules as any other Oracle Client, so you can exist TNS configuration.

#### TNS Admin
The application will use the first TNS using the precedence:

````
1: --tnsAdmin parameter
2: $TNS_ADMIN (OS environment variable)
3: $ORACLE_HOME/network/admin (OS environment variable)
````

How to override the default TNS Admin:
``` shell
java -jar mcQueryTester --config=demo.cfg --tnsAdmin=/home/oracle/tns
```

#### OJDBC Properties
You can customize the JDBC configuration using your own OJDBC properties files.

1) Create an new ojdbc property file, example 'my_ojdbc.properties' :
``` config
oracle.jdbc.allowedLogonVersion=11
oracle.jdbc.thinForceDNSLoadBalancing=true
```

2) Then, update the mcQueryTester config file to include the 'jdbc.property_file' as below:
``` config
jdbc.property_file=/home/oracle/test/my_ojdbc.properties
```

## I) Others
### SQL ID Preview
If you want to seed a preview of SQL_ID generated to the query being tested, enable this option in the config file:
``` config
sql.preview_sqlid=yes
```

### Output behavior
If you want omit the detail of message generated by the tool, you can disable them with these options in config file:
``` config
options.show_phase_times=no
options.show_progress_messages=no
```
Where show_phase_times control if the Elapsed time will be calculated per phase, and show_progress_messages control if the log messages will be printed in the output.


And you should see anything like this in the output when start the test:
``` shell
27/12/2024 18:02:12: Getting SQL Id
27/12/2024 18:02:12: Calculated SQL ID (Preview): f52s6k68h0rxm
```

## Restrictions
Current version has the following restrictions:
- Named Bind Variables is not supported (but you can use positional variables)
- Only one SQL script file can be used at same time
- Only one SQL statement is supported per SQL script file, do not try to put multiple statements separated by ';'

NOTE: Review all bind variables if you get 'Missing IN or OUT parameter at index' error message.