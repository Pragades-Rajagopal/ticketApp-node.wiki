# Welcome to the ticketApp-node wiki!

Ticket tool is designed using Node.js, Express and SQLite database.

## Debugging steps
* Application is not reachable (with VPN connected), open the development server and try accessing the application as localhost http://localhost:9191/ticket-tool
If the application is reachable in localhost, check if the port dev:serve:9191 is working in inbound and outbound rules.
* If not working in localhost, check for the service tt_tool and it should be running. (after every patching activity in the dev server, service needs to be started manually!)
* CSV download operations is not working, check in ./public/exports directory (for EXPORT ALL) if a new file is created in this directory after clicking on EXPORT links.
* Need to debug exportAllCSV() function for EXPORT ALL and exportPrevMon() function for EXPORT FOR X month
* Check if the data is fetched from the respective function in Model / proper arguments are passed in the above functions
* Resolution is not added/deleted from the CONFIG page, debug newResolution_put() function for insert & update operations and deleteResolution() function for delete operation

* Database operation issue, check for the respective function in Model
* Data handshake between the Controller and Model might have corrupted due to some logic issue
* Check if the database connection is established by debugging database/database.js file by enabling logs
* Another issue might be due table lock created by multiple user operations
* Move data.sqlite3 file to other directory and place it back (this will remove session locks created by some main stream operations)
* Restart the service finally!

## Housekeeping activities
* CSV exports will create files in ./public/exports directory and accumulate over time. All the files can be deleted periodically (expected less than 100MB/year)
* Log files will be generated in ./logs directory and can be deleted periodically

