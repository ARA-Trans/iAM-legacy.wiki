# Purpose
The purpose of the iAM software is to provide access to and report results from the attached analysis engine.  It is NOT to store or modify asset inventory or condition data.

# Elements
There are three elements that are part of the system:
1. The User Interface which takes input from the user or allows the user to modify existing analysis-related data.
2. The Reporting system which provides data from the analysis or the data sources to the user (i.e., overall condition reports)
3. Infrastructure, which provides services that support the first two functions

Each element is discussed in more detail below.

## User Interfaces
These interfaces do one of two tasks:
1. Get information from the user (i.e., the filter to use with a report)
2. Allow the user to navigate to different features (i.e., a menu)

There are several UIs that will be needed:
### General
* Login
* Main Menu (shown automatically if the user is already logged in)
* Security
* Datasources
* Calculated Fields

### Analysis
* Budget
* Treatment
* Performance
* Committed Projects
* Scenarios

## Reports
Reports provide data in a variety of formats to the user.  There are two distinct elements to the reporting function:  the reporting engine and the report definitions.  The former create the reports while the latter tells the system what to include.

Reports that will be required for this work include:
* Condition, Tabular
* Condition, Chart
* Condition, Map
* Budget Required
* Suggested Work
* Scenario Comparisons, Tabular
* Scenario Comparisons, Chart

## Infrastructure
There are two infrastructure items that will be critical to this effort and will need to be associated with the core of the project (although they should exist as modules):  the Analysis Engine and the Local Data store.  All other items should be provided through a **plug-in system**.  The plug in types that will be expected are:
* Data sources (asset inventory and condition data)
* Authentication