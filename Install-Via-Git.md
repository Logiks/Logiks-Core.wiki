# Installation Of Logiks Core Via GIT

### Basic Installation : Install Logiks Core

* Clone the remote Logiks repositary from https://github.com/Logiks/Logiks-Core.git into a local folder on your webserver, call it LOGIKS-ROOT. `git clone https://github.com/Logiks/Logiks-Core.git ./`

* Give write permissions to tmp folder.

* Create a folder default within apps: `mkdir apps/default`

* Clone the blank app repositary from https://github.com/LogiksApps/App-blank.git into the default folder using: `git clone https://github.com/LogiksApps/App-blank.git apps/default/`

* Now to connect the database:
> Edit the file config/jsonConfig/db.json using your fav editor.
> Update the data in GLOBALS>core with the respective valid data.
> Run the 3 files schema-coredb.sql, data-coredb.sql in sequence on the core database from the sql folder.

* Check for proper file permission.

* Done, your basic blank app is ready to be accessed using url:
> If installed directly on server : <http://{server/hostname}/>
> If installed within a folder on server : <http://{server/hostname}/{LOGIKS-ROOT}>


***

### Advanced Installation : Install CMS

* Create a folder cms within apps: `mkdir apps/cms`

* Clone CMS app repositary from https://github.com/LogiksApps/Logiks-CMS.git into the cms folder using: `git clone https://github.com/LogiksApps/Logiks-CMS.git apps/cms/`

* Run the 2 files schema.sql, data.sql in sequence on the core database from the sql folder in apps/cms.

* Check for proper file permission.

* Adding additional required modules for CMS to work
> git clone https://github.com/LogiksPlugins/navigator.git plugins/modules/navigator/
> git clone https://github.com/LogiksPlugins/dashboard.git plugins/modules/dashboard/
> git clone https://github.com/LogiksPlugins/forms.git plugins/modules/forms/
> git clone https://github.com/LogiksPlugins/reports.git plugins/modules/reports/

* Finalizing : give write access to the apps/default folder for using CMS content editors.

* Done, CMS is ready to be used using 
> URL : <http://{server/hostname}/?site=cms>
> Userid : root
> Password : password