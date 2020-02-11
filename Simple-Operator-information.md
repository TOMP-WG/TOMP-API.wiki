The operator information normally doesn't need authorization nor authentication.

You can simply create endpoints (tip: generate them with editor.swagger.io. See [[generating openApi server]]) in the language you prefer and attach them to a database/file system you have. Deploy the server code to a server, configure the database access and off you go!

The available endpoints are (comparable with GBFS, extended with extra fare information):
* stations 
* regions (just names)
* information (information about the TO, can be extended later on)
* calendar (opening days)
* opening hours 
* pricing plan (extended regarding GFBS, all pricing parts can be described now)
* available assets (returning asset-types & amounts that are available, per location)
* alerts

For planning purposes the available-assets should be implemented. More accurate information will be provided during the planning phase, calling the planning-options endpoint. 