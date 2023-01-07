

* User logs in
* User clicks "Import highlights"
* Frontend sends request to backend, with user's Google account access code
* Backend queries Gdrive API to process highlights, and stores them in database
* Backend signals to frontend that it finished processing
* Frontend queries database to retrieve highlights and displays them


Periodically, the backend should check for new highlights in Gdrive.
* Look at the Play Books GDrive folder. 
* Identify any files that were updated since the previous check.
* Re-import the highlights from that file (delete previous ones for that file/book)

