[[images/ENF-P4.png]]

This script analyzes raw export data from Wassenburg Process Manager to generate box plots containing per weekday use/disinfection frequency of flexible endoscopes. It automatically generates a box plot for every scope type in the export data. This allows for an accurate determination of the number of required endoscopes in a clinical setting.

An example Process Manager file is provided. Run runexample.py to generate the box plot show above. Note that the titles of the columns in the Process Manager export might not be identical to the ones used in this script. If this is the case, change them to the corresponding titles in your export file.