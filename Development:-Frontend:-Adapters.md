## Content  <!-- omit in toc -->

- [IdbAdapter](#idbadapter)
  - [idbAdapter.getDBInstance()](#idbadaptergetdbinstance)
  - [idbAdapter.getDBTransaction(dbInstance, accessMode)](#idbadaptergetdbtransactiondbinstance-accessmode)
  - [idbAdapter.getUser()](#idbadaptergetuser)
  - [idbAdapter.getTheme()](#idbadaptergettheme)
  - [idbAdapter.setTheme(theme)](#idbadaptersetthemetheme)
  - [idbAdapter.setUser(name, type)](#idbadaptersetusername-type)
  - [idbAdapter.removeUser()](#idbadapterremoveuser)
  - [idbAdapter.setViewState(value)](#idbadaptersetviewstatevalue)
  - [idbAdapter.getViewState()](#idbadaptergetviewstate)
  - [idbAdapter.removeViewState()](#idbadapterremoveviewstate)
- [ZHAWo Adapeter](#zhawo-adapeter)
  - [ZhawoAdapter.exports.getMensaResource(facilityId, date)](#zhawoadapterexportsgetmensaresourcefacilityid-date)
  - [ZhawoAdapter.exports.getAllMensas()](#zhawoadapterexportsgetallmensas)
  - [ZhawoAdapter.exports.getScheduleResource(route, name, startDate, rangeAroundDate)](#zhawoadapterexportsgetscheduleresourceroute-name-startdate-rangearounddate)
  - [ZhawoAdapter.exports.convertSchedule(schedule)](#zhawoadapterexportsconvertscheduleschedule)
  - [ZhawoAdapter.exports.resolveOverlaps(schedule)](#zhawoadapterexportsresolveoverlapsschedule)
  - [ZhawoAdapter.exports.getPossibleNames()](#zhawoadapterexportsgetpossiblenames)
  - [ZhawoAdapter.exports.getFreeRoomsJson()](#zhawoadapterexportsgetfreeroomsjson)
  - [ZhawoAdapter.exports.convertFreeRooms(freeRooms)](#zhawoadapterexportsconvertfreeroomsfreerooms)
  - [ZhawoAdapter.exports.getVszhawEvents()](#zhawoadapterexportsgetvszhawevents)
  - [ZhawoAdapter.exports.handleError(err, url)](#zhawoadapterexportshandleerrorerr-url)
- [getVszhawFeed()](#getvszhawfeed)

<a name="IdbAdapter"></a>

## IdbAdapter
Adapter used to interact with idb

**Kind**: global class  

<a name="IdbAdapter+getDBInstance"></a>

### idbAdapter.getDBInstance()
Async function that opens idb on client.
If idb instance does not exist it creates one.

resolves promise once done

**Kind**: instance method of [<code>IdbAdapter</code>](#IdbAdapter)  
<a name="IdbAdapter+getDBTransaction"></a>

### idbAdapter.getDBTransaction(dbInstance, accessMode)
Function that return dbInstance used to make transactions

**Kind**: instance method of [<code>IdbAdapter</code>](#IdbAdapter)  

| Param | Type |
| --- | --- |
| dbInstance | <code>\*</code> | 
| accessMode | <code>string</code> | 

<a name="IdbAdapter+getUser"></a>

### idbAdapter.getUser()
Async function that return the saved user from idb

**Kind**: instance method of [<code>IdbAdapter</code>](#IdbAdapter)  
<a name="IdbAdapter+getTheme"></a>

### idbAdapter.getTheme()
Async function that return saved theme

**Kind**: instance method of [<code>IdbAdapter</code>](#IdbAdapter)  
<a name="IdbAdapter+setTheme"></a>

### idbAdapter.setTheme(theme)
Async function that saves theme to idb

**Kind**: instance method of [<code>IdbAdapter</code>](#IdbAdapter)  

| Param | Type |
| --- | --- |
| theme | <code>string</code> | 

<a name="IdbAdapter+setUser"></a>

### idbAdapter.setUser(name, type)
Async function saves user to idb

**Kind**: instance method of [<code>IdbAdapter</code>](#IdbAdapter)  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| type | <code>string</code> | 

<a name="IdbAdapter+removeUser"></a>

### idbAdapter.removeUser()
Async function that removes saved user from db

**Kind**: instance method of [<code>IdbAdapter</code>](#IdbAdapter)  
<a name="IdbAdapter+setViewState"></a>

### idbAdapter.setViewState(value)
Async function that saves current ViewState to idb

**Kind**: instance method of [<code>IdbAdapter</code>](#IdbAdapter)  

| Param | Type |
| --- | --- |
| value | <code>number</code> | 

<a name="IdbAdapter+getViewState"></a>

### idbAdapter.getViewState()
Async function that gets saved ViewState from idb

**Kind**: instance method of [<code>IdbAdapter</code>](#IdbAdapter)  
<a name="IdbAdapter+removeViewState"></a>

### idbAdapter.removeViewState()
Async function that removes saved ViewState from idb

**Kind**: instance method of [<code>IdbAdapter</code>](#IdbAdapter)  

## ZHAWo Adapeter
Contains functions that handle everything ZHAW

<a name="ZhawoAdapter"></a>


<a name="ZhawoAdapter.exports.getMensaResource"></a>

### ZhawoAdapter.exports.getMensaResource(facilityId, date)
Function that make Api call to get Mensa Info for specified mensa

**Kind**: static method of [<code>ZhawoAdapter</code>](#ZhawoAdapter)  

| Param | Type |
| --- | --- |
| facilityId | <code>number</code> | 
| date | <code>string</code> | 

<a name="ZhawoAdapter.exports.getAllMensas"></a>

### ZhawoAdapter.exports.getAllMensas()
Function that make api call to get all mensa facilities.

**Kind**: static method of [<code>ZhawoAdapter</code>](#ZhawoAdapter)  
<a name="ZhawoAdapter.exports.getScheduleResource"></a>

### ZhawoAdapter.exports.getScheduleResource(route, name, startDate, rangeAroundDate)
Function that gets week schedule for specified user
to improve loading time it also loads weeks around specified start date

**Kind**: static method of [<code>ZhawoAdapter</code>](#ZhawoAdapter)  

| Param | Type |
| --- | --- |
| route | <code>string</code> | 
| name | <code>string</code> | 
| startDate | <code>Date</code> | 
| rangeAroundDate | <code>number</code> | 

<a name="ZhawoAdapter.exports.convertSchedule"></a>

### ZhawoAdapter.exports.convertSchedule(schedule)
Function to make rendering of multiple events in the same slot possible, also helps with coordinating which schedules to fetch from the api and allows for nice event indicators in Week Navigation and Month

Receives schedule for exactly one week

**Kind**: static method of [<code>ZhawoAdapter</code>](#ZhawoAdapter)  

| Param | Type |
| --- | --- |
| schedule | <code>\*</code> | 

<a name="ZhawoAdapter.exports.resolveOverlaps"></a>

### ZhawoAdapter.exports.resolveOverlaps(schedule)
Function that rebuilds schedule to resolve resolveOverlaps
returns new schedule

**Kind**: static method of [<code>ZhawoAdapter</code>](#ZhawoAdapter)  

| Param | Type |
| --- | --- |
| schedule | <code>\*</code> | 

<a name="ZhawoAdapter.exports.getPossibleNames"></a>

### ZhawoAdapter.exports.getPossibleNames()
Function makes api call to get all possible user names.

**Kind**: static method of [<code>ZhawoAdapter</code>](#ZhawoAdapter)  
<a name="ZhawoAdapter.exports.getFreeRoomsJson"></a>

### ZhawoAdapter.exports.getFreeRoomsJson()
Async Function that makes an api call to get all the Free rooms for the current day.
returns array containing all the time slots and the free rooms in said time slot.

**Kind**: static method of [<code>ZhawoAdapter</code>](#ZhawoAdapter)  
<a name="ZhawoAdapter.exports.convertFreeRooms"></a>

### ZhawoAdapter.exports.convertFreeRooms(freeRooms)
Function that converts freeRooms Object to an array.

**Kind**: static method of [<code>ZhawoAdapter</code>](#ZhawoAdapter)  

| Param | Type |
| --- | --- |
| freeRooms | <code>\*</code> | 

<a name="ZhawoAdapter.exports.getVszhawEvents"></a>

### ZhawoAdapter.exports.getVszhawEvents()
Function that makes api call to get next vszhaw event.

**Kind**: static method of [<code>ZhawoAdapter</code>](#ZhawoAdapter)  
<a name="ZhawoAdapter.exports.handleError"></a>

### ZhawoAdapter.exports.handleError(err, url)
Function used output errors of api calls

**Kind**: static method of [<code>ZhawoAdapter</code>](#ZhawoAdapter)  

| Param | Type |
| --- | --- |
| err | <code>\*</code> | 
| url | <code>string</code> | 

<a name="getVszhawFeed"></a>

## getVszhawFeed()
Function that makes api call to get vszhaw feed

**Kind**: global function  
