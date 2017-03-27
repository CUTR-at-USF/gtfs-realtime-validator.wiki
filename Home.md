#### Table of Contents
* [1 Introduction](#intro)  
  * [1.1 What is GTFS-RT](#gtfs-rt) 
  * [1.2 Need for validator](#need)
  * [1.3 Roadmap](#roadmap)
* [2 Technical Overview](#overview)  
  * [2.1  Building the project](#build)
  * [2.2  Sequence Diagram](#sequence)
  * [2.3  API](#api)
  * [2.4  Rules](#rules)
  * [2.5  Sample feeds](#samples)

<a name="intro"/>

## 1. Introduction
This application can be used to validate [General Transit Feed Specification Real Time (GTFS-rt)](https://developers.google.com/transit/gtfs-realtime/) feeds.  GTFS-rt is a real-time complement to the original [GTFS format](https://developers.google.com/transit/gtfs/), used to present transit route, schedule, and stop data.  GTFS-rt data changes many times within a minute, while GTFS data only changes a few times a year.

*Please note that this project is still under development and will not fully perform the intended task of monitoring a GTFS-Realtime feed and logging the errors.*

<a name="gtfs-rt"/>

### 1.1 What is the GTFS-RT format
From the [developer site for GTFS-RT](https://developers.google.com/transit/gtfs-realtime/),  
"GTFS-realtime is a feed specification that allows public transportation agencies to provide realtime updates about their fleet to application developers. It is an extension to GTFS (General Transit Feed Specification), an open data format for public transportation schedules and associated geographic information. GTFS-realtime was designed around ease of implementation, good GTFS interoperability and a focus on passenger information."

These feeds are now becoming an industrial standard for real-time transit data.  

<a name="need"/>

### 1.2 Need for a validator 
GTFS and GTFS-realtime have become dominant formats for open data in the transit industry. While the GTFS format has a GTFS Feed Validator, no such open-source tool currently exists for GTFS-rt.

<a name="roadmap"/>

### 1.3 Roadmap

There is a [roadmap](https://github.com/CUTR-at-USF/gtfs-realtime-validator/wiki/Roadmap) for the project.

<a name="overview"/>

## 2. Technical Overview
This project will implement a tool that takes a GTFS and GTFS-rt feed as input, and examines the GTFS-rt feed to determine if it properly meets GTFS-rt best practices, both those explicitly listed in the spec and those based on the needs of consuming applications.

<a name="build"/>

### 2.1 Building the project

To build the project, please see the main project [README](https://github.com/CUTR-at-USF/gtfs-realtime-validator).

<a name="sequence"/>

### 2.2 Sequence Diagram
![GTFS-Realtime Validator sequence diagram](http://i.imgur.com/1YgAf8E.png)

<a name="api"/>

### 2.3 API
This project has a [RESTful API](https://github.com/CUTR-at-USF/gtfs-realtime-validator/wiki/RESTful-API) that is used to start and monitor feeds.

<a name="rules"/>

### 2.4 Rules

This project uses rules to validate feeds:

1. [List of Validation Rules](https://github.com/CUTR-at-USF/gtfs-realtime-validator/wiki/List-of-Validation-Rules)
1. [Rules and Test Cases](https://github.com/CUTR-at-USF/gtfs-realtime-validator/wiki/Rules-and-Test-Cases)

<a name="samples"/>

### 2.5 Sample Feeds

Here are some sample feeds you can use to test the current validation tool:

* **Hillsborough Area Regional Transit (HART)**
 * [GTFS](http://gohart.org/google/google_transit.zip)
 * GTFS-rt
   * TripUpdates ([Protocol Buffer](http://api.tampa.onebusaway.org:8088/trip-updates), [Debug plain text](http://api.tampa.onebusaway.org:8088/trip-updates?debug))
    * VehiclePositions ([Protocol Buffer](http://api.tampa.onebusaway.org:8088/vehicle-positions), [Debug plain text](http://api.tampa.onebusaway.org:8088/vehicle-positions?debug))