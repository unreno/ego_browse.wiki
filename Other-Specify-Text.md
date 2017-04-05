#	Other Specify Text

There are/were bugs regarding the export of the other specify text values.

The first occured with exported data was imported and the associated id in the otherSpecifyText field was not updated. This text was then effectively lost.

The second was on csv export. All the records were exported regardless of containing any data and the actual data wasn't exported. Newer versions of EGO Web corrected this.


Rather than update our EGO Web, we created another version of EGO Web running on my Mac and import a database dump (not the ego web export). A few modifications were then made to update the database and app and then exported the csv from the new version of EGO Web.

*	on the production server
	*	noted the encryptionKey in app/protected/config/main.php
	*	dumped the current database
*	on the development server
	* cloned the github repository
	* effectively ran the app/initialize.sh script
	* copied the encryptionKey from the old to the new app/protected/config/main.php
	* imported the production database with
	* mysql -u root egoweb < <(zcat 20170329152705.egoweb.sql.gz)
	* updated the development database with 2 apparently needed fields
	* mysql -u root egoweb -e "ALTER TABLE matchedAlters ADD interviewId1 INT(11)"
	* mysql -u root egoweb -e "ALTER TABLE matchedAlters ADD interviewId2 INT(11)"
	* pointed apache's DocumentRoot to the cloned repo app/
	* restarted apache
	* Data Processing > Study > Select All > Export Other Specify Data


