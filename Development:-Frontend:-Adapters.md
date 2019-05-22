# Adapters

<a name="IdbAdapter"></a>

## IdbAdapter
Adapter used to interact with idb

**Kind**: global class  

* [IdbAdapter](#IdbAdapter)
    * [.getDBInstance()](#IdbAdapter+getDBInstance)
    * [.getDBTransaction(dbInstance, accessMode)](#IdbAdapter+getDBTransaction)
    * [.getUser()](#IdbAdapter+getUser)
    * [.getTheme()](#IdbAdapter+getTheme)
    * [.setTheme(theme)](#IdbAdapter+setTheme)
    * [.setUser(name, type)](#IdbAdapter+setUser)
    * [.removeUser()](#IdbAdapter+removeUser)
    * [.setViewState(value)](#IdbAdapter+setViewState)
    * [.getViewState()](#IdbAdapter+getViewState)
    * [.removeViewState()](#IdbAdapter+removeViewState)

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

<a name="getMensaResource"></a>

## getMensaResource(facilityId, date)
Function that make Api call to get Mensa Info for specified mensa

**Kind**: global function  

| Param | Type |
| --- | --- |
| facilityId | <code>number</code> | 
| date | <code>string</code> | 

<a name="getAllMensas"></a>

## getAllMensas()
Function that make api call to get all mensa facilities

**Kind**: global function  
<a name="getScheduleResource"></a>

## getScheduleResource(route, name, startDate, rangeAroundDate)
Function that gets week schedule for specified user
to improve loading time it also loads weeks around specified start date

**Kind**: global function  

| Param | Type |
| --- | --- |
| route | <code>string</code> | 
| name | <code>string</code> | 
| startDate | <code>Date</code> | 
| rangeAroundDate | <code>number</code> | 

<a name="convertSchedule"></a>

## convertSchedule(schedule)
Function to make rendering of multiple events in the same slot possible, also helps with coordinating which schedules to fetch from the api and allows for nice event indicators in Week Navigation and Month

Receives schedule for exactly one week

**Kind**: global function  

| Param | Type |
| --- | --- |
| schedule | <code>\*</code> | 

<a name="resolveOverlaps"></a>

## resolveOverlaps(schedule)
Function that rebuilds schedule to resolve resolveOverlaps
returns new schedule

**Kind**: global function  

| Param | Type |
| --- | --- |
| schedule | <code>\*</code> | 

<a name="getPossibleNames"></a>

## getPossibleNames()
Function makes api call to get all possible user names

**Kind**: global function  
<a name="getFreeRoomsJson"></a>

## getFreeRoomsJson()
Async Function that makes an api call to get all the Free rooms for the current day.
returns array containing all the time slots and the free rooms in said time slot

**Kind**: global function  
<a name="convertFreeRooms"></a>

## convertFreeRooms(freeRooms)
Function that converts freeRooms Object to an array.

**Kind**: global function  

| Param | Type |
| --- | --- |
| freeRooms | <code>\*</code> | 

<a name="getVszhawFeed"></a>

## getVszhawFeed()
Function that makes api call to get vszhaw feed

**Kind**: global function  
<a name="getVszhawEvents"></a>

## getVszhawEvents()
Function that makes api call to get next vszhaw event

**Kind**: global function  
<a name="handleError"></a>

## handleError(err, url)
Function used output errors of api calls

**Kind**: global function  

| Param | Type |
| --- | --- |
| err | <code>\*</code> | 
| url | <code>string</code> | 

