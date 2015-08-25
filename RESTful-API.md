# Introduction

The web client of the gtfs-realtime-validator runs using a series of calls to an REST API. The calls are made to the endpoint at `localhost:8080/api/`. 

## Order of restful calls for basic operations

In order to monitor a feed the following methods must be invocated in order 
1. POST /gtfs 
This method will download the GTFS feed to the server and return an gtfs-feed object. This object will contain an ID for the given feed. This will be used later when starting to monitor the GTFS-Realtime Feed. 

2. POST /gtfs-rt
An URL of a real-time feed is sent to the server. This is added to the database and the corresponding ID is returned. You must associate an GTFS id with any real-time feed this can be gotten from the previous step. 

3. GET /gtfs-rt/{id}/monitor
Once the rt feed is added, we trigger the monitor action(a background task) for the given feed Id. This will monitor for any errors and logs them in the database. 

4. GET /gtfs-rt/{id}
If the monitoring has started, a call to this resource will return the errors and warnings of the feed.