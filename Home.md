## Summary

Tool generates a HTML Notice file based on the identifications made for the project.

The output will contain an entry for each BOM Component. Each entry will have links to display:

 All paths ID-ed to the Component (if option is selected)
 All copyright strings extracted from the text files identified to it (if option is selected)
 All licenses identified to the component and ability to display text
The output can be controlled by supplying custom attribute tools against your Code Center application.  See configuration for more information.

The tool can also generate a text file for each component (if option is selected)

To run:

Create/edit the configuration property file.
Unzip the package.
Navigate to /bin/
Run  NoticeReportTool (bat or sh) -config <location of configuration file> -application <black duck application type: PROTEX | CODECENTER> -project
Command Line Arguments

-config:  Location of the configuration file required for the Notice Report Tool.  Absolute path only.

-application:  The Black Duck application that will be used to generate the report.  Use Code Center for attribute specific generation.

-project:  The name of the Protex project, used instead of the configuration file 'project.name' property.  Useful in case of automation.
