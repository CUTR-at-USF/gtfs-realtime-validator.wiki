## NOTE - This page is deprecated - for implemented rules see the [Rules Implemented](https://github.com/CUTR-at-USF/gtfs-realtime-validator/blob/master/Rules_Implemented.md) page.


Following list is arranged according to the specifications at the reference page:   
[https://developers.google.com/transit/gtfs-realtime/reference](https://developers.google.com/transit/gtfs-realtime/reference). 

<ul>
    <li><a href="#FeedMessage">FeedMessage</a>
      <ul>
        <li><a href="#FeedHeader">FeedHeader</a>
          <ul>
            <li><a href="#Incrementality">Incrementality</a>
          </li></ul>
        </li>
        <li><a href="#FeedEntity">FeedEntity</a>
          <ul>
            <li><a href="#TripUpdate">TripUpdate</a>
              <ul>
                <li><a href="#TripDescriptor">TripDescriptor</a>
                  <ul>
                    <li><a href="#ScheduleRelationship_TripDescriptor">
                      ScheduleRelationship</a></li>
                  </ul>
                </li>
                <li><a href="#VehicleDescriptor">VehicleDescriptor</a></li>
                <li><a href="#StopTimeUpdate">StopTimeUpdate</a>
                  <ul>
                    <li><a href="#StopTimeEvent">StopTimeEvent</a></li>
                    <li><a href="#ScheduleRelationship_StopTimeUpdate">
                        ScheduleRelationship</a></li>
                  </ul>
                </li>
              </ul>
            </li>
            <li><a href="#VehiclePosition">VehiclePosition</a>
              <ul>
                <li><a href="#TripDescriptor">TripDescriptor</a>
                  <ul>
                    <li><a href="#ScheduleRelationship_TripDescriptor">
                        ScheduleRelationship</a></li>
                  </ul>
                </li>
                <li><a href="#Position">Position</a></li>
              </ul>
            </li>
            <li><a href="#Alert">Alert</a>
              <ul>
                <li><a href="#TimeRange">TimeRange</a></li>
                <li><a href="#EntitySelector">EntitySelector</a>
                  <ul>
                    <li><a href="#TripDescriptor">TripDescriptor</a>
                      <ul>
                        <li><a href="#ScheduleRelationship_TripDescriptor">
                            ScheduleRelationship</a></li>
                      </ul>
                    </li>
                  </ul>
                </li>
                <li><a href="#Cause">Cause</a></li>
                <li><a href="#Effect">Effect</a></li>
                <li><a href="#TranslatedString">TranslatedString</a>
                  <ul>
                    <li><a href="#Translation">Translation</a></li>
                  </ul>
                </li>
              </ul>
            </li>
          </ul>
        </li>
      </ul>
    </li>
</ul>

<a name="FeedMessage"/>

## Feed Message

Each message in the stream is obtained as a response to an appropriate HTTP GET request. A real-time feed is always defined with relation to an existing GTFS feed. All the entity ids are resolved with respect to the GTFS feed.

Contains following fields 
* Feed Header 
* Feed Entity
 * Trip Update
 * Vehicle Position
 * Alert

***

<a name="FeedHeader"/>

### Feed Header
Metadata about a feed, included in feed messages.

Contains following fields
* *gtfs_realtime_version*
 * Current version should be 1.0 *(warning)*
* *incrementality* (optional?)
 * Must be **FULL_DATASET** OR **DIFFERENTIAL** *(error)*
 * TODO: check if the DIFFERENTIAL is supported 
 * TODO: if supported check what other data should be checked along with this
* *timestamp*
 * Timestamps should be populated for all elements *(warning)*
 * All timestamps must be in POSIX time (i.e., number of seconds since January 1st 1970 00:00:00 UTC) *(failure)*

***

<a name="FeedEntity"/>

### Feed Entity
A definition (or update) of an entity in the transit feed. If the entity is not being deleted, exactly one of 'trip_update', 'vehicle' and 'alert' fields should be populated.

Contains following fields
* id
  * must be Feed-unique 
  * Must be incremental (Larger than the previous entity)* is_deleted (bool)

 *is_deleted
  * only for incremental fetches
  * Boolean value 
  * TODO: find out the status of Differential and what this is for

* trip_update
* vehicle
* alert

#### Trip Update

* trip(TripDescriptor)
 * Frequency-based trip_updates must contain trip_id and start_time (failure)
 * TODO: How to find if frequancy based?
* vehicle(VehicleDescriptor)
 * id is mandatory
* stop_time_update(StopTimeUpdate)(repeated)
 * stop_time_updates for a given trip_id must be sorted by increasing stop_sequence
* timestamp(uint64)
 * POSIX time
 * on or before current server time?
 * Strongly recomended to provide timestamp (WARNING) if delay is given
* delay
 * TODO: why do we need stop_time update AND delay?
 * precceeds trip level details. 

* /StopTimeUpdate
 * stop_sequance(uint32)
  * corrosponds to stop_times.txt
 * stop_id(string)
  * corrosponds to stops.txt
 *arrival(StopTimeEvent)
 *departure(StopTimeEvent)
  * if SHEDULED both arrival/departure times (What are given in the GTFS feed) should be specified
  * if SKIPPED values are optional
  * if NO_DATA values should be empty
 * schedule_relationship
  -ENUM SheduleRelationship (SHEDULED*, SKIPPED, NO_DATA)

 * //StopTimeEvent
  * delay(int32)
   * Used when relative to existing GTFS feed
   * (+late -early 0ontime)
   * in seconds TODO: upper/lower limits?
   * If only delay is provided in a stop_time_update (and not a time), then the GTFS stop_times.txt must contain arrival_times and/or * * departure_times for all stops referenced in the GTFS-rt feed
  * time(int64)
   * Time in POSIX format
   * if delay is provided should be (GTFS sheduled time + delay)//TODO: shoulld this be checked? time takes precedence
  *uncertainty(int32)
   * 0 certain 
   * ommited uncertainty unknown

#### Vehicle

* trip(TripDescriptor)
* vehicle(VehicleDescriptor)
* position(Position)
* current_stop_sequance(uint32)
 * TODO: should this be madndatory (https://groups.google.com/d/msg/gtfs-realtime/InkJvE8eKw4/qPXUn3AMAHUJ)
 * Empty or Greater than 0?, less than the the number of stops in the given trip
* stop_id
 * TODO: find if mandatory
 * The value must be the same as in stops.txt in the corresponding GTFS feed.
* current_status
 * empty OR
 * ENUM VehicleStopStatus (INCOMING_AT,STOPPED_AT,IN_TRANSIT_TO)
* timestamp
 * POSIX time
 * Less than current time
* congestion_level
 * ENUM CongestionLevel (UNKNOWN_CONGESTION_LEVEL,RUNNING_SMOOTHLY,STOP_AND_GO,CONGESTION,SEVERE_CONGESTION)
* occupancy_status
 * ENUM OccupancyStatus (EMPTY,MANY_SEATS_AVAILABLE,FEW_SEATS_AVAILABLE,STANDING_ROOM_ONLY,CRUSHED_STANDING_ROOM_ONLY,FULL,NOT_ACCEPTING_PASSENGERS)

* /TripDescriptor
????????????All route_ids provided in the GTFS-rt feed must appear in the GTFS data (failure)

* /VehicleDescriptor

#### Alert

* active_period(Timerange)
 * Can be empty/single or repeated times
 * TODO: How should overlaping times be handled?

* informed_entity(EntitySelector)
 
* cause(Cause)
  -ENUM Cause(UNKNOWN_CAUSE,OTHER_CAUSE,TECHNICAL_PROBLEM,STRIKE,
DEMONSTRATION,ACCIDENT,HOLIDAY,WEATHER,MAINTENANCE,CONSTRUCTION,
POLICE_ACTIVITY,MEDICAL_EMERGENCY)

* effect(Effect)
  -ENUM Effect(NO_SERVICE,REDUCED_SERVICE,SIGNIFICANT_DELAYS,DETOUR,
ADDITIONAL_SERVICE,MODIFIED_SERVICE,OTHER_EFFECT,UNKNOWN_EFFECT,STOP_MOVED)
 
* url(Translated String)
  * Check if URL is accesible? 
  -TODO: find if beyond the scope
 * header_text(Translated String)
 * description (Translated String)

* Timerange
 * start 
  * POSIX time
 * end
  * POSIX time
  * end must be greater than to start
 * TODO: figure out the reasonable bounds