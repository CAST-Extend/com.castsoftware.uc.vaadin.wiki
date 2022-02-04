Welcome to the com.castsoftware.uc.vaadin wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [Vaadin versions compatibility](#compatibility)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Metamodel diagram](#diagram)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
   - [List of quality rules - per technical criteria](#rulespertc)
- [Known issues](#knownissues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#releasenotes)

<a name="introduction"></a>
# Introduction 
This extension adds basic support for **Vaadin**.        

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application makes usage of Vaadin as presentation layer. Use cases like KD, quality assessments, AFP count.     

<a name="compatibility"></a>
# Vaadin versions compatibility

This extension is compatible with old versions of Vaadin: version tested is 7.x    
TODO: add a table of all version of Vaadin, and add comments : supported or non tested.   

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.4 to 8.3.42, and will be also in future versions.
It relies on SDK.      

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of a JEE analysis.

<a name="operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
none.        

<a name="analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
* The JEE Analyzer will run on the selected source code, and save Java objects in the Analysis Service.
  * This Vaadin extension will run at Application level, and wil produce log messages in the ApplicationExtensions log.               

<a name="checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed              

<a name="expect"></a>
# What results can you expect?

<a name="objects"></a>
## List of custom objects
none   

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
|  callLink       | Java field      |  Java method    | based on parameters of @AddListener annotation                     |



<a name="diagram"></a>
## Metamodel diagram    

N/A    

<a name="graphical"></a>
## Sample graphical view in Enlighten

TBC   


<a name="rules"></a>
## List of quality rules
none    


<a name="knownissues"></a>
# Known issues 

<a name="limitations"></a>
# Limitations and potential enhancements

- Provide a TCC configuration      
- Provide a configuration for SecurityAnalyzer  (.blackbox.xml file). So far, the attempt was not conclusive (try to define Component getters as input).   

<a name="releasenotes"></a>
# Extension versions Release Notes

## Version 1.0.0
Initial public version.   
Basic linking from View to Component, based on @AddListener annotation and on naming convertion: Views named xxxView and components named xxxComponent.   


