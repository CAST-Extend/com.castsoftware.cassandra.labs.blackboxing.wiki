Welcome to the com.castsoftware.cassandra.labs.blackboxing wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a set of blackbox files defining additional `target methods` for NoSQL injection as well as SendCredential methods.

<a name="situation"></a>
# In what situation should you install this extension?    
* When your JEE or .Net application interacts with Apache Cassandra, and you want to enable User input check Data flow analyzer with accurate results regarding NoSQL injection QRs.    

How can one notice such a configuration is required ?     
* When the architecture review revealed that the application interacts with Apache Cassandra with a supported client.    
* When some of these client methods are listed in the SecurityAnalyzer.log after the message :    
**`2022-01-10 04:07:00,181 [1] INFO  Method without neither implementation nor definition for the current flaw search:`**      
...    
[cassandra-driver-core-3.4.0]com.datastax.driver.core.Session.prepare(ref [java40]java.lang.String)
[cassandra-driver-core-3.4.0]com.datastax.driver.core.Session.execute(ref [cassandra-driver-core-3.4.0]com.datastax.driver.core.Statement)
[cassandra-driver-core-3.4.0]com.datastax.driver.core.Session.execute(ref [cassandra-driver-core-3.4.0]com.datastax.driver.core.Statement)
[cassandra-driver-core-3.4.0]com.datastax.driver.core.Session.close()
[cassandra-driver-core-3.4.0]com.datastax.driver.core.BatchStatement.+ctor()
[cassandra-driver-core-3.4.0]com.datastax.driver.core.BatchStatement.add(ref [cassandra-driver-core-3.4.0]com.datastax.driver.core.Statement)
...

This means these methods are called by your application.    
Indeed some of them need a semantic definition:    
* `NoSql.write` for methods reading or writing to the Cassandra database    
* `Sanitization (mode="clear")` for methods performing SQL parameter binding to the Cassandra database    
* `Network.sendCredential` for methods using a Username or a Password as parameter.        

**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | class package name                        | promoted in AIP since V. |
| -------------------------|:----------------------------------------- |:------------------------ |
| DataStax Java Driver for Apache Cassandra | Session                  | not yet                  |
| DataStax Java Driver for Apache Cassandra | BoundStatement           | not yet                  |
| DataStax Java Driver for Apache Cassandra | SessionBuilder and subclasses | not yet             |
| CassandraCSharpDriver for .Net            | CqlCommand               | not yet                  |
| CassandraCSharpDriver for .Net            | Session                  | not yet                  |

**Upside** (not yet implemented)

| Library name             | class package name                        | status                  |
| -------------------------|:----------------------------------------- |:----------------------- |
| Spring Data for Apache Cassandra| CassandraTemplate + CassandraOperations | Not yet defined |  
| Cassandra Thrift API      | org.apache.cassandra.thrift               | Not yet defined |    
| Other java clients        | TBD                                       | Not yet defined |       
| Other .Net clients        | TBD                                       | Not yet defined |    

and more to come as soon as reported by observation in the field and systematic researches


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.15** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the 4 custom blackbox named **`sqli.sani.JEE.Datastax_1.0.0`**, **`sendCredentials.JEE.Datastax_1.0.0`**, **`sqli.JEE.Datastax_1.0.0`** and **`sqli.NET.CassandraCSharpDriver_1.0.0`** (version will vary) has been loaded correctly as follow:              

2022-02-19 03:48:47,960 [1] INFO  Load custom blackbox files
2022-02-19 03:48:47,960 [1] INFO  Load blackbox files in active extension folders
2022-02-19 03:48:47,990 [1] INFO  Adding blackbox C:/CARL/carl_windows_2.0.0.20220103/extensions/com.castsoftware.cassandra.labs.blackboxing.1.0.0\configuration\blackboxes\sendcredentials.JEE.Datastax.blackbox.xml
2022-02-19 03:48:47,995 [1] INFO  Validating sendCredentials.JEE.Datastax_1.0.0
2022-02-19 03:48:48,010 [1] INFO  Adding blackbox C:/CARL/carl_windows_2.0.0.20220103/extensions/com.castsoftware.cassandra.labs.blackboxing.1.0.0\configuration\blackboxes\sqli.JEE.Datastax.blackbox.xml
2022-02-19 03:48:48,015 [1] INFO  Validating sqli.JEE.Datastax_1.0.0
2022-02-19 03:48:48,017 [1] INFO  Adding blackbox C:/CARL/carl_windows_2.0.0.20220103/extensions/com.castsoftware.cassandra.labs.blackboxing.1.0.0\configuration\blackboxes\sqli.NET.CassandraCSharpDriver.blackbox.xml
2022-02-19 03:48:48,023 [1] INFO  Validating sqli.NET.CassandraCSharpDriver_1.0.0    
...    

Please note that the sanitization blackbox( file prefixed by `8418`) will be loaded only for the corresponding flaw search : `NoSQL injection`, so right before the following banner :   
!!!Process flaw 23 of 30: Avoid NoSQL injection & Avoid NoSQL injection through API requests (target=Nosql.write)   


<a name="expect"></a>
# What results can you expect?

Dataflow analysis will be enabled correctly for JEE and .Net applications using Datastax clients to interact with Apache Cassandra.   
As a consequence, you may get flaws found in the SecurityAnalyzer log for `Avoid NoSQL injection & Avoid NoSQL injection through API requests`, and violations displayed in the Dashboard, as follow:     

TOBE :  add a screen-shot of Dashboard   


<a name="rules"></a>
## List of quality rules

none defined, but the set of NoSQL injection rules will be further **enabled** thanks to this extension:   
8418 - Avoid NoSQL injection   
8514 - Avoid NoSQL injection through API requests   

Also the hard-coded credentials rule will be further **enabled** thanks to this extension:   
8222 - Avoid hard-coded credentials

<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- Extend the coverage: define more methods, from current drivers as well as other client APIs   


<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial publication
* Define NoSQLi target methods for `DataStax Java Driver for Apache Cassandra` and for `CassandraCSharpDriver for .Net`.    
* Define sendCredential target methods for `DataStax Java Driver for Apache Cassandra`
   



