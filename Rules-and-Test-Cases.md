** NOTE - These rules are not yet fully implemented - for implemented rules see https://github.com/CUTR-at-USF/gtfs-realtime-validator/blob/master/Rules_Implemented.md.


#Introduction

This page lists the rules that are to be tested in the GTFS-Realtime Validator.

###Sources for the rules

The initial set of rules for this project were taken from the [summer of code project ideas page](https://github.com/opentripplanner/OpenTripPlanner/wiki/2015-Google-Summer-of-Code-Ideas).  
See the [GTFS-realtime mailing list ](https://groups.google.com/forum/#!topic/gtfs-realtime/GVZL77KvfXg) for an extensive discussion.
Feel free to send any additional rules that should be added to the GTFS-RT mailing list. 

###Table of Warnings
| Warning ID  | Warning Description       |
|-------------|---------------------------|
|[w001](#w001)|Timestamps should be populated for all elements|
|[w002](#w002)|vehicle_id should be populated in trip_update|
|[w003](#w003)|If both vehicle positions and trip updates are provided, VehicleDescriptor or TripDescriptor values should match between the two feeds|
|[w004](#w004)||

###Table of Errors
| Error ID    | Error Description         |
|-------------|---------------------------|
|[e001](#e001)|All timestamps must be in POSIX time (i.e., number of seconds since January 1st 1970 00:00:00 UTC)|
|[e002](#e002)|stop_time_updates for a given trip_id must be sorted by increasing stop_sequence (this should always be enforced whether or not the feed contains the stop_sequence field). A TripUpdate can have multiple stop_time_updates (e.g., one prediction per stop) - so, this shouldn't be monitored across multiple feed messages, just in a single message.|
|[e003](#e003)|All trip_ids provided in the GTFS-rt feed must appear in the GTFS data|
|[e004](#e004)|All route_ids provided in the GTFS-rt feed must appear in the GTFS data|
|[e005](#e005)|If only delay is provided in a stop_time_event (and not a time), then the GTFS stop_times.txt must contain arrival_times and/or departure_times for all stops referenced in the GTFS-rt feed (i.e., not just timepoints)|
|[e006](#e006)|Frequency-based trip_updates must contain trip_id and start_time|
|[e007](#e007)|If more than more trip_update has the same vehicle_id, then all trips must belong to the same block, and the arrival predictions for each trip must match the sequential order for the trips in the block.  For example, if we have trip_ids 1, 2, and 3 that all belong to the same block, and the vehicle trips trip 1, then trip 2, and then trip 3, the arrival predictions should increase chronologically for trips 1, 2, and 3.  For example, trip 3 predictions shouldn't be earlier than trip 2 predictions.|
|[e008](#e008)|If a GTFS block (defined by block_id in trips.txt) contains multiple references to the same stopId (i.e., the bus visits the same stopId more than once in the same block), but in different trips, then in the GTFS-rt data the tripId for each TripUpdate.TripDescriptor must be provided.  In this case, the bus wouldn't visit the same stopId more than once in the same trip.|
|[e009](#e009)|If a GTFS trip contains multiple references to the same stopId (i.e., the bus visits the same stopId more than once in the SAME trip), then in the GTFS-rt data the stop_sequence for each TripUpdate.StopTimeUpdate must be provided.|

***

The rules have been categorized according to the feeds that need to be checked in order to to identify the problem. They are as follows, 

1. Warning/Error can be identified by observing a single entity
 1. Only need to observe a single type of entity
2. Warning/Error can be identified by going through all the entities in a feed instance
3. Warning/Error can be identified by matching entities in two feeds
4. Warning/Error can be identified by observing a GTFS-Realtime Feed and the associated GTFS Feed
 1. If a condition in the GTFS-Realtime Feed is met compare values with associated GTFS file
 2. If a condition in the GTFS Feed is met compare values with associated GTFS-Realtime feed

These rules are listed with the following information 
* **Error/Warning ID**
* **Description**
* **Test Cases**
 * ***Input(s) provided***
 * ***Expected Output***
 * ***Error format(optional)***

***

###Warning/Error can be identified by observing a single entity

<a name="w001"/>
####ID: w001

**Description:**  
Timestamps should be populated for all elements

**Test Cases**

1. Negative Test Case  
***Input(s) provided***  
GTFS-Realtime feed without timestamps  
***Expected Output***  
Return an error object with the iteration, error count and with the correct error id  
***Example:***  
```javascript
{ id:"w001",  
  message:"Timestamps should be populated for all elements",  
  feedId:"id",  
  itterationId:10,  
  elements:["$.FeedMessage.FeedHeader.timestamp"]  
}
```

2. Positive Test Case  
***Input(s) provided***  
GTFS-RT Feed with time-stamps on all entities  
***Expected Output***  
Empty error object returned  

<a name="e001"/>
####ID: e001

**Description:**  
All timestamps must be in POSIX time (i.e., number of seconds since January 1st 1970 00:00:00 UTC)

**Test Cases**

1. Negative Test Case  
***Input(s) provided***  
Feed with time stamp in a non-unix format  
***Expected Output***  
Return an error object with the iteration, error count and with the correct error id  
***Example:***  
```javascript
{ id:"e001",  
  message:"All timestamps must be in POSIX time",  
  feedId:"id",  
  itterationId:10,  
  elements:["$.FeedMessage.FeedHeader.timestamp","$.FeedMessage.FeedEntity.TripUpdate.timestamp"]  
}
```

2. Positive Test Case  
***Input(s) provided***  
GTFS-RT Feed with time-stamps with unix-format  
***Expected Output***  
Empty error object returned  

_All units and ranges for all fields such as speed, latitude/longitude, bearing, etc. should be validated._

####ONLY Requires checking entities of a specific type
<a name="w002"/>
####ID: w002

**Description:**  
`vehicle_id` should be populated in `trip_update`

**Test Cases**

1. Negative Test Case  
***Input(s) provided***  
`Trip_Update` Feed without `vehicle_id`  
***Expected Output***  
Return an error object with the iteration, error count and with the error id  
***Error format***  
`{id:w002, count:xx, entities{id1, id2, id3, id4 ...}}`

2. Positive Test Case  
***Input(s) provided***  
`Trip_Update` GTFS-RT Feed with `vehicle_id` fields populated  
***Expected Output***  
Empty error object returned  

***

###REQUIRES going through all entitites in the feed

<a name="e002"/>
####ID: e002

**Description:**  
stop_time_updates for a given trip_id must be sorted by increasing stop_sequence (this should always be enforced whether or not the feed contains the stop_sequence field). A TripUpdate can have multiple stop_time_updates (e.g., one prediction per stop) - so, this shouldn't be monitored across multiple feed messages, just in a single message. 

**Test Cases**

1. Negative Test Case  
***Input(s) provided***  
`TripUpdate` feed with `stop_time_update` in non-ascending order  
***Expected Output***  
Return an error object with the iteration, error count and with the correct error id  
***Example:***  
```javascript
{ id:"e002",  
  message:"stop_time_updates for a given trip_id must be sorted by increasing stop_sequence",  
  feedId:"id",  
  itterationId:10,  
  elements:["$.FeedMessage.FeedEntity.TripUpdate.stop_time_update[10]",
"$.FeedMessage.FeedEntity.TripUpdate.stop_time_update[11]"]  
}
```

2. Positive Test Case  
***Input(s) provided***  
`TripUpdate` feed with `stop_time_update` in ascending order 
***Expected Output***  
Empty error object returned  

***

###REQUIRES checking if two entity types exist and if so match the corrosponding values in the entities 

<a name="e002"/>
####ID: e002

**Description:**  
stop_time_updates for a given trip_id must be sorted by increasing stop_sequence (this should always be enforced whether or not the feed contains the stop_sequence field). A TripUpdate can have multiple stop_time_updates (e.g., one prediction per stop) - so, this shouldn't be monitored across multiple feed messages, just in a single message. 

**Test Cases**

1. Negative Test Case  
***Input(s) provided***  
`TripUpdate` feed with `stop_time_update` in non-ascending order  
***Expected Output***  
Return an error object with the iteration, error count and with the correct error id  
***Error format***  
`{id:e001, count:xx, entities{id1, id2, id3, id4 ...}}`

2. Positive Test Case  
***Input(s) provided***  
`TripUpdate` feed with `stop_time_update` in ascending order 
***Expected Output***  
Empty error object returned  

<a name="w003"/>
####ID: w003

**Description:**  
If both vehicle positions and trip updates are provided, VehicleDescriptor or TripDescriptor values should match between the two feeds. 

**Test Cases**

1. Negative Test Case  
***Input(s) provided***  
both `Vehicle_Position` and `Trip_Update` feeds provided. With non matching `VehicleDescriptior` and `TripDescriptor`  
***Expected Output***  
Return an error object with the iteration, error count and with the correct error id  
***Error format***  
`{id:e001, count:xx, entities{id1, id2, id3, id4 ...}}`

2. Positive Test Case 1  
***Input(s) provided***  
Correctly formatted  `Vehicle_Position` feed without a `Trip_Update` feed provided.  
***Expected Output***  
Empty error object returned  

2. Positive Test Case 2  
***Input(s) provided***  
Correctly formatted  `Trip_Update` feed without a `Vehicle_Position` feed provided.  
***Expected Output***  
Empty error object returned  

2. Positive Test Case 3  
***Input(s) provided***  
both `Vehicle_Position` and `Trip_Update` feeds provided. With matching `VehicleDescriptior` and `TripDescriptor`  
***Expected Output***   
Empty error object returned  

***

###REQUIRES checking values in an GTFS and a GTFS-rt feed  

<a name="e003"/>
####ID: e003

**Description:**  
All trip_ids provided in the GTFS-rt feed must appear in the GTFS data  

**Test Cases**

1. Negative Test Case  
***Input(s) provided***  
`TripUpdate` feed with `trip_id` non existant in associated the GTFS feed  
***Expected Output***  
Return an error object with the iteration, error count and with the correct error id  
***Error format***  
```javascript
{ id:"e003",  
  message:"All trip_ids provided in the GTFS-rt feed must appear in the GTFS data",  
  feedId:"id",  
  itterationId:10,  
  elements:["$.FeedMessage.FeedEntity[x].TripUpdate.Trip.trip_id",
"$.FeedMessage.FeedEntity[y].TripUpdate.Trip.trip_id"]  
}
```

2. Positive Test Case  
***Input(s) provided***  
`TripUpdate` feed with `trip_id` present in associated the GTFS feed  
***Expected Output***  
Empty error object returned  

<a name="e004"/>
####ID: e004

**Description:**  
All route_ids provided in the GTFS-rt feed must appear in the GTFS data 

**Test Cases**

1. Negative Test Case  
***Input(s) provided***  
GTFS feed without the trip_ids on the Gtfs-rt feed  
***Expected Output***  
Return an error object with the iteration, error count and with the correct error id  
***Error format***  
`{id:e001, count:xx, entities{id1, id2, id3, id4 ...}, rt-id}`

2. Positive Test Case  
***Input(s) provided***  
Correctly formated GTFS-RT Feed  
***Expected Output***  
Empty error object returned  

***

####REQUIRES checking values in an entity and if condition is met match with a GTFS feed  

<a name="e005"/>
####ID: e005

**Description:**  
If only delay is provided in a stop_time_event (and not a time), then the GTFS stop_times.txt must contain arrival_times and/or departure_times for all stops referenced in the GTFS-rt feed (i.e., not just timepoints)  

**Test Cases**  

1. Negative Test Case  
***Input(s) provided***  
GTFS-Rt feed with only delay in stop_time_event without a corrosponding GTFS arival_time/departure_time entries  
***Expected Output***  
Return an error object with the iteration, error count and with the correct error id  
***Error format***  
`{id:e001, count:xx, entities{id1, id2, id3, id4 ...}, rt-id}` 

2. Positive Test Case 1 
***Input(s) provided***  
Correctly formated GTFS-RT Feed with only delay in stop_time_event And corrosponding GTFS-Realtime Feed  
***Expected Output***  
Empty error object returned  

3. Positive Test Case 2 
***Input(s) provided***  
Correctly formated GTFS-RT Feed with only times in stop_time_event Without corrosponding GTFS-Realtime Feed  
***Expected Output***  
Empty error object returned  

####REQUIRES checking GTFS feeds field(s) IF a condition in the GTFS feed is met  

<a name="e006"/>
####ID: e006

**Description:**  
Frequency-based `trip_updates` must contain `trip_id` and `start_time`  

**Test Cases**

1. Negative Test Case  
***Input(s) provided***  
GTFS feed with frequancy trip_update without trip_id  
***Expected Output***  
Return an error object with the iteration, error count and with the correct error id  
***Error format***  
`{id:e001, count:xx, entities{id1, id2, id3, id4 ...}, rt-id}`  

2. Negative Test Case  
***Input(s) provided***  
GTFS feed with frequancy trip_update without start_time  
***Expected Output***  
Return an error object with the iteration, error count and with the correct error id  
***Error format***  
`{id:e001, count:xx, entities{id1, id2, id3, id4 ...}, rt-id}`

3. Positive Test Case  
***Input(s) provided***  
GTFS feed with frequancy based trip and an RT feed with valid trip_update with trip_id   
***Expected Output***  
Empty error object returned  

4. Positive Test Case  
***Input(s) provided***  
GTFS feed with non-frequancy based trip and an RT feed without trip_update with trip_id  
***Expected Output***  
Empty error object returned  