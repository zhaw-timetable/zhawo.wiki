## Content  <!-- omit in toc -->

- [Overview](#overview)
- [Functions](#functions)
- [Constants](#constants)
- [setCurrentUser](#setcurrentuser)
- [getPossibleNames](#getpossiblenames)
- [toggleDrawer](#toggledrawer)
- [logout](#logout)
- [changeTheme](#changetheme)
- [setDayView](#setdayview)
- [setViewState](#setviewstate)
- [getViewState](#getviewstate)
- [Constants](#constants-1)
- [getAllMensas](#getallmensas)
- [getMenuPlan](#getmenuplan)
- [swipeRight](#swiperight)
- [swipeLeft](#swipeleft)
- [gotoDay](#gotoday)
- [Constants](#constants-2)
- [fetchFreeRoomData](#fetchfreeroomdata)
- [getFreeRoomsByTime](#getfreeroomsbytime)
- [changeFloor](#changefloor)
- [Constants](#constants-3)
- [getSchedule](#getschedule)
- [swipeRight](#swiperight-1)
- [swipeLeft](#swipeleft-1)
- [gotoDay](#gotoday-1)
- [clearSearch](#clearsearch)
- [Constants](#constants-4)
- [getVszhawFeed](#getvszhawfeed)
- [getVszhawEvents](#getvszhawevents)

## Overview

The backend consists of the following modules:


- **Express server application**: Handles HTTP requests from frontend and redirection to persistance layer or third-party adapters.
- **Persistence layer**: Handles caching of more resource intensive requests such as room search. Implemented with basic file system using JSON file in the prototype. Can be extended by database if functionality requires.
- **REST API adapter**: Handles HTTP fetch requests to the CampusInfo API.
- **RSS feed adapter**: Handles fetching of RSS feed from vszhaw.

## Functions

## Constants

<dl>
<dt><a href="#setCurrentUser">setCurrentUser</a></dt>
<dd><p>Dispatches action to set a specific user as the current global user
requries username and type (student, teacher)</p>
</dd>
<dt><a href="#getPossibleNames">getPossibleNames</a></dt>
<dd><p>Dispatches action to make API call to fetch all Usernames</p>
</dd>
<dt><a href="#toggleDrawer">toggleDrawer</a></dt>
<dd><p>Dispatches action to toggle Drawer State in Store</p>
</dd>
<dt><a href="#logout">logout</a></dt>
<dd><p>Dispatches action to remove current global user and remove View State from DB</p>
</dd>
<dt><a href="#changeTheme">changeTheme</a></dt>
<dd><p>Dispatches action to set a global theme
requries theme type (darkTheme,lightTheme)</p>
</dd>
<dt><a href="#setDayView">setDayView</a></dt>
<dd><p>Dispatches action to set if dayview or not (=weekview)</p>
</dd>
<dt><a href="#setViewState">setViewState</a></dt>
<dd><p>Dispatches action to set current ViewState</p>
</dd>
<dt><a href="#getViewState">getViewState</a></dt>
<dd><p>Dispatches action to read saved ViewSate from idb and sets it as current ViewState</p>
</dd>
</dl>

<a name="setCurrentUser"></a>

## setCurrentUser
Dispatches action to set a specific user as the current global user
requries username and type (student, teacher)

**Kind**: global constant  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| type | <code>string</code> | 

<a name="getPossibleNames"></a>

## getPossibleNames
Dispatches action to make API call to fetch all Usernames

**Kind**: global constant  
<a name="toggleDrawer"></a>

## toggleDrawer
Dispatches action to toggle Drawer State in Store

**Kind**: global constant  
<a name="logout"></a>

## logout
Dispatches action to remove current global user and remove View State from DB

**Kind**: global constant  
<a name="changeTheme"></a>

## changeTheme
Dispatches action to set a global theme
requries theme type (darkTheme,lightTheme)

**Kind**: global constant  

| Param | Type |
| --- | --- |
| value | <code>string</code> | 

<a name="setDayView"></a>

## setDayView
Dispatches action to set if dayview or not (=weekview)

**Kind**: global constant  

| Param | Type |
| --- | --- |
| value | <code>boolean</code> | 

<a name="setViewState"></a>

## setViewState
Dispatches action to set current ViewState

**Kind**: global constant  

| Param | Type |
| --- | --- |
| value | <code>number</code> | 

<a name="getViewState"></a>

## getViewState
Dispatches action to read saved ViewSate from idb and sets it as current ViewState

**Kind**: global constant  

## Constants

<dl>
<dt><a href="#getAllMensas">getAllMensas</a></dt>
<dd><p>Dispatches action to make API call to fetch all mensas</p>
</dd>
<dt><a href="#getMenuPlan">getMenuPlan</a></dt>
<dd><p>Dispatches action to get menuplan for specific facility on specific date</p>
</dd>
<dt><a href="#swipeRight">swipeRight</a></dt>
<dd><p>Dispatches action to perform swipe right</p>
</dd>
<dt><a href="#swipeLeft">swipeLeft</a></dt>
<dd><p>Dispatches action to perform swipe left</p>
</dd>
<dt><a href="#gotoDay">gotoDay</a></dt>
<dd><p>Dispatches action to navigate to a specific targetDate</p>
</dd>
</dl>

<a name="getAllMensas"></a>

## getAllMensas
Dispatches action to make API call to fetch all mensas

**Kind**: global constant  
<a name="getMenuPlan"></a>

## getMenuPlan
Dispatches action to get menuplan for specific facility on specific date

**Kind**: global constant  

| Param | Type |
| --- | --- |
| facilityId | <code>string</code> | 
| facilityName | <code>string</code> | 
| date | <code>Date</code> | 

<a name="swipeRight"></a>

## swipeRight
Dispatches action to perform swipe right

**Kind**: global constant  
<a name="swipeLeft"></a>

## swipeLeft
Dispatches action to perform swipe left

**Kind**: global constant  
<a name="gotoDay"></a>

## gotoDay
Dispatches action to navigate to a specific targetDate

**Kind**: global constant  

| Param | Type |
| --- | --- |
| targetDate | <code>Date</code> | 


## Constants

<dl>
<dt><a href="#fetchFreeRoomData">fetchFreeRoomData</a></dt>
<dd><p>Dispatches action to make API call to fetch free room data</p>
</dd>
<dt><a href="#getFreeRoomsByTime">getFreeRoomsByTime</a></dt>
<dd><p>Dispatches action to get free rooms by time between parameters for
startTime and endTime</p>
</dd>
<dt><a href="#changeFloor">changeFloor</a></dt>
<dd><p>Dispatches action to change selected floor</p>
</dd>
</dl>

<a name="fetchFreeRoomData"></a>

## fetchFreeRoomData
Dispatches action to make API call to fetch free room data

**Kind**: global constant  
<a name="getFreeRoomsByTime"></a>

## getFreeRoomsByTime
Dispatches action to get free rooms by time between parameters for
startTime and endTime

**Kind**: global constant  

| Param | Type |
| --- | --- |
| startTime | <code>string</code> | 
| endTime | <code>string</code> | 

<a name="changeFloor"></a>

## changeFloor
Dispatches action to change selected floor

**Kind**: global constant  

| Param | Type |
| --- | --- |
| selectedFloor | <code>string</code> | 


## Constants

<dl>
<dt><a href="#getSchedule">getSchedule</a></dt>
<dd><p>Dispatches action to get Schedule for user
Differentiates between logged in user and user in search</p>
</dd>
<dt><a href="#swipeRight">swipeRight</a></dt>
<dd><p>Dispatches action to perform swipe right</p>
</dd>
<dt><a href="#swipeLeft">swipeLeft</a></dt>
<dd><p>Dispatches action to perform swipe left</p>
</dd>
<dt><a href="#gotoDay">gotoDay</a></dt>
<dd><p>Dispatches action to set current view day in store</p>
</dd>
<dt><a href="#clearSearch">clearSearch</a></dt>
<dd><p>Dispatches action to clear current search from store</p>
</dd>
</dl>

<a name="getSchedule"></a>

## getSchedule
Dispatches action to get Schedule for user
Differentiates between logged in user and user in search

**Kind**: global constant  

| Param | Type |
| --- | --- |
| route | <code>string</code> | 
| name | <code>string</code> | 
| startDate | <code>string</code> | 

<a name="swipeRight"></a>

## swipeRight
Dispatches action to perform swipe right

**Kind**: global constant  
<a name="swipeLeft"></a>

## swipeLeft
Dispatches action to perform swipe left

**Kind**: global constant  
<a name="gotoDay"></a>

## gotoDay
Dispatches action to set current view day in store

**Kind**: global constant  

| Param | Type |
| --- | --- |
| targetDate | <code>Date</code> | 

<a name="clearSearch"></a>

## clearSearch
Dispatches action to clear current search from store

**Kind**: global constant  

## Constants

<dl>
<dt><a href="#getVszhawFeed">getVszhawFeed</a></dt>
<dd><p>Dispatches action to make api call to get vszhaw rss feed</p>
</dd>
<dt><a href="#getVszhawEvents">getVszhawEvents</a></dt>
<dd><p>Dispatches action to make api request to get next zszhaw event</p>
</dd>
</dl>

<a name="getVszhawFeed"></a>

## getVszhawFeed
Dispatches action to make api call to get vszhaw rss feed

**Kind**: global constant  
<a name="getVszhawEvents"></a>

## getVszhawEvents
Dispatches action to make api request to get next zszhaw event

**Kind**: global constant  
