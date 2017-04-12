
##	Data Extraction

The production installation of EGO web is outdated but we will not be upgrading due to potential issues.

The current version does not import xml data correctly, although this is no longer an issue as the data is being re-entered.
In addition, the current version does not corrected export "other specify" data.
And finally, 3 (or 4) of the survey's questions have answers with the same values. (ie Yes = 1 and No = 1).
The csv exported data for these fields therefore have no useful value.
We have opted not to edit and correct the survey due to it historically breaking after doing such. 

So, to correct these issues, the database will be imported to a separate "post-production" machine running a newer version of egoweb.
A couple fields will be added to the database as is needed by this newer version.
These question's answer's values will be corrected.
Then the csv data will be exported from this new post-production version.


