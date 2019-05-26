## Content  <!-- omit in toc -->

- [Overview](#overview)
- [CampusInfoAdapter : <code>object</code>](#campusinfoadapter--codeobjectcode)
  - [CampusInfoAdapter.exports.getScheduleResource(route, name, startDate, days) ⇒ <code>Promise</code>](#campusinfoadapterexportsgetscheduleresourceroute-name-startdate-days--codepromisecode)
  - [CampusInfoAdapter.exports.getPossibleNames(route) ⇒ <code>Promise</code>](#campusinfoadapterexportsgetpossiblenamesroute--codepromisecode)
  - [CampusInfoAdapter.exports.getFacilities() ⇒ <code>Promise</code>](#campusinfoadapterexportsgetfacilities--codepromisecode)
  - [CampusInfoAdapter.exports.getMensaResource(facilityId, date) ⇒ <code>Promise</code>](#campusinfoadapterexportsgetmensaresourcefacilityid-date--codepromisecode)
  - [CampusInfoAdapter.filterMenuPlansByFacilityId(menuPlans, facilityId) ⇒](#campusinfoadapterfiltermenuplansbyfacilityidmenuplans-facilityid-)
- [Objects](#objects)
- [Functions](#functions)
- [VszhawAdapter : <code>object</code>](#vszhawadapter--codeobjectcode)
- [getVszhawRSS() ⇒ <code>Promise</code>](#getvszhawrss--codepromisecode)
- [getVszhawEvents() ⇒ <code>Promise</code>](#getvszhawevents--codepromisecode)
- [Constants](#constants)
- [Functions](#functions-1)
- [createFreeRoomsJson](#createfreeroomsjson)
- [defaultSlots](#defaultslots)
- [createFreeRoomsObject() ⇒](#createfreeroomsobject-)
- [logToFile](#logtofile)
- [toRes(res, [status])](#toresres-status)

## Overview

The backend consists of the following modules:


- **Express server application**: Handles HTTP requests from frontend and redirection to persistance layer or third-party adapters.
- **Persistence layer**: Handles caching of more resource intensive requests such as room search. Implemented with basic file system using JSON file in the prototype. Can be extended by database if functionality requires.
- **REST API adapter**: Handles HTTP fetch requests to the CampusInfo API.
- **RSS feed adapter**: Handles fetching of RSS feed from vszhaw.


<a name="CampusInfoAdapter"></a>

## CampusInfoAdapter : <code>object</code>
Functions that handle all communication with CampusInfo Api.

**Kind**: global namespace  

- [Overview](#overview)
- [CampusInfoAdapter : <code>object</code>](#campusinfoadapter--codeobjectcode)
  - [CampusInfoAdapter.exports.getScheduleResource(route, name, startDate, days) ⇒ <code>Promise</code>](#campusinfoadapterexportsgetscheduleresourceroute-name-startdate-days--codepromisecode)
  - [CampusInfoAdapter.exports.getPossibleNames(route) ⇒ <code>Promise</code>](#campusinfoadapterexportsgetpossiblenamesroute--codepromisecode)
  - [CampusInfoAdapter.exports.getFacilities() ⇒ <code>Promise</code>](#campusinfoadapterexportsgetfacilities--codepromisecode)
  - [CampusInfoAdapter.exports.getMensaResource(facilityId, date) ⇒ <code>Promise</code>](#campusinfoadapterexportsgetmensaresourcefacilityid-date--codepromisecode)
  - [CampusInfoAdapter.filterMenuPlansByFacilityId(menuPlans, facilityId) ⇒](#campusinfoadapterfiltermenuplansbyfacilityidmenuplans-facilityid-)
- [Objects](#objects)
- [Functions](#functions)
- [VszhawAdapter : <code>object</code>](#vszhawadapter--codeobjectcode)
- [getVszhawRSS() ⇒ <code>Promise</code>](#getvszhawrss--codepromisecode)
- [getVszhawEvents() ⇒ <code>Promise</code>](#getvszhawevents--codepromisecode)
- [Constants](#constants)
- [Functions](#functions-1)
- [createFreeRoomsJson](#createfreeroomsjson)
- [defaultSlots](#defaultslots)
- [createFreeRoomsObject() ⇒](#createfreeroomsobject-)
- [logToFile](#logtofile)
- [toRes(res, [status])](#toresres-status)

<a name="CampusInfoAdapter.exports.getScheduleResource"></a>

### CampusInfoAdapter.exports.getScheduleResource(route, name, startDate, days) ⇒ <code>Promise</code>
Async Function that gets schedule for a given user starting at start date and for the given amount of days from the Campus Api.

**Kind**: static method of [<code>CampusInfoAdapter</code>](#CampusInfoAdapter)  
**Returns**: <code>Promise</code> - On success the promise will be resolved with a JSON object.<br>
On error the promise will be rejected with an { status: 404 }.  

| Param     | Type                | Description   |
| --------- | ------------------- | ------------- |
| route     | <code>string</code> |               |
| name      | <code>string</code> |               |
| startDate | <code>Date</code>   |               |
| days      | <code>number</code> | (default = 7) |

<a name="CampusInfoAdapter.exports.getPossibleNames"></a>

### CampusInfoAdapter.exports.getPossibleNames(route) ⇒ <code>Promise</code>
Async Function that get all the possible name for a given group (route) from the Campus Api.

**Kind**: static method of [<code>CampusInfoAdapter</code>](#CampusInfoAdapter)  
**Returns**: <code>Promise</code> - On success the promise will be resolved with a JSON object.<br>
On error the promise will be rejected.  

| Param | Type                | Description                    |
| ----- | ------------------- | ------------------------------ |
| route | <code>string</code> | (lecturers / rooms / students) |

<a name="CampusInfoAdapter.exports.getFacilities"></a>

### CampusInfoAdapter.exports.getFacilities() ⇒ <code>Promise</code>
Async Function that gets a list of all the Mensa Facilities from the Campus Api.

**Kind**: static method of [<code>CampusInfoAdapter</code>](#CampusInfoAdapter)  
**Returns**: <code>Promise</code> - On success the promise will be resolved with a JSON object.<br>
On error the promise will be rejected.  
<a name="CampusInfoAdapter.exports.getMensaResource"></a>

### CampusInfoAdapter.exports.getMensaResource(facilityId, date) ⇒ <code>Promise</code>
Async Function that gets Mensa menus for a given facility from the Campus Api.

**Kind**: static method of [<code>CampusInfoAdapter</code>](#CampusInfoAdapter)  
**Returns**: <code>Promise</code> - On success the promise will be resolved with a JSON object.<br>
On error the promise will be rejected.  

| Param      | Type                |
| ---------- | ------------------- |
| facilityId | <code>number</code> |
| date       | <code>Date</code>   |

<a name="CampusInfoAdapter.filterMenuPlansByFacilityId"></a>

### CampusInfoAdapter.filterMenuPlansByFacilityId(menuPlans, facilityId) ⇒
Function that filters a given list of menu plans for a facilityId.

**Kind**: static method of [<code>CampusInfoAdapter</code>](#CampusInfoAdapter)  
**Returns**: Menu Plan  

| Param      | Type            |
| ---------- | --------------- |
| menuPlans  | <code>\*</code> |
| facilityId | <code>\*</code> |


## Objects

<dl>
<dt><a href="#VszhawAdapter">VszhawAdapter</a> : <code>object</code></dt>
<dd><p>Functions that handle all communication with the vszhaw webpage</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#getVszhawRSS">getVszhawRSS()</a> ⇒ <code>Promise</code></dt>
<dd><p>Async Function that reads rss feed from vszhaw.ch</p>
</dd>
<dt><a href="#getVszhawEvents">getVszhawEvents()</a> ⇒ <code>Promise</code></dt>
<dd><p>Async Function that gets all vszhaw events for the current month.</p>
</dd>
</dl>

<a name="VszhawAdapter"></a>

## VszhawAdapter : <code>object</code>
Functions that handle all communication with the vszhaw webpage

**Kind**: global namespace  
<a name="getVszhawRSS"></a>

## getVszhawRSS() ⇒ <code>Promise</code>
Async Function that reads rss feed from vszhaw.ch

**Kind**: global function  
**Returns**: <code>Promise</code> - On success the promise will be resolved with a list of articles.  
<a name="getVszhawEvents"></a>

## getVszhawEvents() ⇒ <code>Promise</code>
Async Function that gets all vszhaw events for the current month.

**Kind**: global function  
**Returns**: <code>Promise</code> - On success the promise will be resolved with an array.  














## Constants

<dl>
<dt><a href="#createFreeRoomsJson">createFreeRoomsJson</a></dt>
<dd><p>Async Function that creates new freeRooms Object using createFreeRoomsObject and then writes it to a json file.</p>
</dd>
<dt><a href="#defaultSlots">defaultSlots</a></dt>
<dd><p>Default slots</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#createFreeRoomsObject">createFreeRoomsObject()</a> ⇒</dt>
<dd><p>Async Function that creates a Object that contains all free Rooms for current day.</p>
</dd>
</dl>

<a name="createFreeRoomsJson"></a>

## createFreeRoomsJson
Async Function that creates new freeRooms Object using createFreeRoomsObject and then writes it to a json file.

**Kind**: global constant  
<a name="defaultSlots"></a>

## defaultSlots
Default slots

**Kind**: global constant  
<a name="createFreeRoomsObject"></a>

## createFreeRoomsObject() ⇒
Async Function that creates a Object that contains all free Rooms for current day.

**Kind**: global function  
**Returns**: Object containing all free Rooms  


<a name="logToFile"></a>

## logToFile
Function used to write to log file.

**Kind**: global constant  

| Param | Type                |
| ----- | ------------------- |
| file  | <code>string</code> |
| text  | <code>string</code> |



<a name="toRes"></a>

## toRes(res, [status])
Creates a callback that proxies node callback style arguments to an Express Response object.

**Kind**: global function  

| Param    | Type                          | Default          | Description                    |
| -------- | ----------------------------- | ---------------- | ------------------------------ |
| res      | <code>express.Response</code> |                  | Express HTTP Response          |
| [status] | <code>number</code>           | <code>200</code> | Status code to send on success |

**Example**  
```javascript
list(req, res) {
			collection.find({}, toRes(res));
}
```



