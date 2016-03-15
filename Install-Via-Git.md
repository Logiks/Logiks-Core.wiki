# Installation Of Logiks Core Via GIT

* Clone the remote Logiks repositary from https://github.com/Logiks/Logiks-Core.git into a local folder on your webserver, call it LOGIKS-ROOT. `git clone https://github.com/Logiks/Logiks-Core.git ./`

* Give write permissions to tmp folder.

* Create a folder default within apps: `mkdir apps/default`

* Clone the blank app repositary from https://github.com/LogiksApps/App-blank.git into the default folder using: `git clone https://github.com/LogiksApps/App-blank.git apps/default/`

* Now to connect the database:
> Edit the file config/jsonConfig/db.json using your fav editor.
> Update the data in GLOBALS>core with the respective valid data.
> Run the 3 files schema-coredb.sql, data-coredb.sql in sequence on the core database from the sql folder.

* Done, your basic blank app is ready to be accessed using url:
> If installed directly on server : <http://{server/hostname}/>
> If installed within a folder on server : <http://{server/hostname}/{LOGIKS-ROOT}>