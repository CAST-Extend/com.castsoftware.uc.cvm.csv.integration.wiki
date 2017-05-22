Welcome to the com.castsoftware.uc.cvm.csv.integration wiki!

# Introduction
This extension integrates violations from 3rd party analyzers, integrated in CVM from NetSPI, and exported as CSV file. It parses the .csv file, match it with an existing AIP file object. Finally the violation is reported as custom Quality Rule.

# Content
InstallScripts : metric tree, SQL proc for custom Set.
Application level extension : .py code.

# CAST AIP compatibility

All AIP versions AIP 7.3.4 to 8.2.x are supported

# Installation instructions
Normal process apply : deploy to Extensions folder, and Manage Extension.
Select **NetSPI CVM security violations integration with AIP**, with appropriate version.

# What results can you expect?

## Additional rules related to security
All custom rules are grouped into a custom Technical Criteria, **Secure Coding - 3rd party analyzers**, contributing to **Security** Health Factor.

# Packaging, delivering and analyzing your source code
To transport the NetSPI .csv file, add a DMT package, named XXX.
Have a single .csv file in this folder. Any name is fine.
CSV file must be compliant to expected format, with at least 3 columns : 
MasterFindingName
AffectedSource
AffectedSourceLine
The order does not matter.
First line of .csv file must reference these column names.

