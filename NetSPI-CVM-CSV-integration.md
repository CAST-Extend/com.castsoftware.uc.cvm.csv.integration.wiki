Welcome to the com.castsoftware.uc.cvm.csv.integration wiki!

# Introduction
This extension integrates violations from 3rd party analyzers, integrated in CVM from NetSPI, and exported as CSV file. It parses the .csv file, match it with an existing AIP file object. Finally the violation is reported as custom Quality Rule.

# Content
InstallScripts : metric tree, SQL proc for custom Set.

Application level extension : .py code.

# CAST AIP compatibility

All AIP versions AIP 7.3.4 to 8.2.x are supported

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Installation instructions
Normal process apply : deploy to Extensions folder, and Manage Extension.
Select **NetSPI CVM security violations integration with AIP**, with appropriate version.

# Operation instructions

After each analysis, it is important to check manually (can be automated) the SDK application level log file. Only this file will tell if the specific processing has been performed correctly. The file name is **ApplicationExtensions.castlog**. Location is in LISA folder and can be found from CAST MS task list as follow:

TODO : INSERT HERE a CMS execution screen-shot

Select task corresponding to Application Level extensions execution

Then click on the link in Statistics panel, and check the log messages. Sample log with correct execution

TODO : INSERT HERE a LogViewer execution screen-shot

Normal log messages: TOBE listed here.

Abnormal execution will be reported as an uncaught exception, or other managed message.

## sample uncaught exception in Application Level extension

```

...
2017-06-06 17:18:04,246 	INFO	MODULMSG ; Body	Running code at the end of an application
 2017-06-06 17:18:05,625 	WARNING	MODULMSG ; Body	plugin has encountered the following error : Traceback (most recent call last):
  File "C:\Program Files\CAST\8.0.1\Binaries\ThirdParty\Python34\Lib\site-packages\cast\application\internal\find_plugins.py", line 50, in call_application_level_extensions
    parameter)
  File "C:\Program Files\CAST\8.0.1\Binaries\ThirdParty\Python34\lib\site-packages\cast\__init__.py", line 95, in _call_extension2
    method(parameter)
  File "C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.an_extension\application_level.py", line 12, in end_application
    my_open_source_file('missing file')
  File "C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.an_extension\application_level.py", line 29, in my_open_source_file
    with open(path, 'rb') as f:
FileNotFoundError: [Errno 2] No such file or directory: 'missing file'

 2017-06-06 17:18:05,626 	INFO	MODULMSG ; Body	Done running plugin com.castsoftware.support.reprocase.sdk.error.management.
 2017-06-06 17:18:05,768 	INFO	MODULMSG ; Body	Running Extensions at application level Done

```



# What results can you expect?

## Additional rules related to security
All custom rules are grouped into a custom Technical Criteria, **Secure Coding - 3rd party analyzers**, contributing to **Security** Health Factor.

# Packaging, delivering and analyzing your source code
To transport the NetSPI .csv file, in addition to the existing DMT packages, add a DMT package of type "Files on you file system" with following attributes (only first time using this extension, then it can be automated).
* Package name = CVM_CSV
* Root folder = a folder containing a unique .csv file.

**CSV file specifications :**
* filename : can be any valid Windows filename.
* encoding : utf-8
* delimiter ';' (semi-column)
* quotechar " (double-quote)
* **CSV file with specific format** : file must be compliant to expected format, with at least 3 columns : 
* MasterFindingName
* AffectedSource
* AffectedSourceLine
* The order does not matter.
First line of .csv file must reference these column names.

# Limitations & evolutions

## Integration assumption
Integration has the following assumption : Security SAST analyzers (having inbound integration to NetSPI) have been run on **same source code** as AIP (outbound integration from NetSPI).

Same source code means:
* same version of application
* no source preparation has been done before AIP analysis (change in folder structure,...)
* source file name in column **AffectedSource **is a subset of AIP source file name (no different root folder)

Whenever the source code analyzed is different, integration cannot happen, because integration is based on source file name and path (AffectedSource).

For this reason, **server analysis cannot be integrated** : Checkmarx or Fortify do analyse DDL files (.sql) whereas AIP onboarding has been performed with Extractor results (.uax and .src files).
 .sql files are not known in the Analysis Service, therefore integration cannot happen.

Other case of mismatch has been observed with .NET technologies:
.vb and.cs source files **seem always analyzed** by Checkmarx or Fortify, even if not referenced in project files.
For AIP, only .vb and.cs source files **referenced by a selected .vbproj or .csproj** will be saved in Analysis Service.

## Evolution - addition of quality rules

Any new rules must be declared in 2 components:
- in partial Metamodel, as a property
- in Metric Tree, with a new metric_id, with PROPID used for the above property. SETID is same for all rules.                

For this purpose, some tooling is proposed separately, in the form of a Labs extension, see 
[link to CSV tooling](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.3rdparty.csv.integration/2.1.5).

The extension code (Python procedural code) has been made generic and does not need to be changed to accept new rules.

## Evolution - addition of non-standard technologies

Due to the requirement for explicit techno filter (if confirmed) in metric tree, no support for non standard technologies has been provided.
Some technologies may be required however : Coldfusion, Shell for sure, maybe RPG ? maybe others ?
To achieve this:
- add the techno filters (after the 37 standard technos) in the generation of metric tree (file IMPLTechnologies.xml).
- add a dependency to corresponding extension (com.castsoftware.shell, version 1.0.6 for Shell, com.castsoftware.uc.ColdFusion, verson 2.2.2 for ColdFusion).
That way one ensure the language is defined in the target KB. (failure to have the extension will make the current extension registration fails, due to undefined techno in the metric tree).
 
