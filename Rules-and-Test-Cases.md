# Introduction

## NOTE - This page is deprecated - for implemented rules see the [Rules Implemented](https://github.com/CUTR-at-USF/gtfs-realtime-validator/blob/master/Rules_Implemented.md) page.

***

### Warning/Error can be identified by observing a single entity

<a name="w001"/>

#### ID: w001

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

#### ID: e001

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

#### ONLY Requires checking entities of a specific type

<a name="w002"/>

#### ID: w002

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

### REQUIRES going through all entities in the feed

<a name="e002"/>

#### ID: e002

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

### REQUIRES checking if two entity types exist and if so match the corrosponding values in the entities 

<a name="e002"/>

#### ID: e002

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

#### ID: w003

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

### REQUIRES checking values in an GTFS and a GTFS-rt feed  

<a name="e003"/>

#### ID: e003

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

#### ID: e004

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

#### REQUIRES checking values in an entity and if condition is met match with a GTFS feed  

<a name="e005"/>

#### ID: e005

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

#### REQUIRES checking GTFS feeds field(s) IF a condition in the GTFS feed is met  

<a name="e006"/>

#### ID: e006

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