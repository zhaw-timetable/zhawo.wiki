## Content  <!-- omit in toc -->

- [Global Actions](#global-actions)
  - [setCurrentUser](#setcurrentuser)
  - [getPossibleNames](#getpossiblenames)
  - [toggleDrawer](#toggledrawer)
  - [logout](#logout)
  - [changeTheme](#changetheme)
  - [setDayView](#setdayview)
  - [setViewState](#setviewstate)
  - [getViewState](#getviewstate)
- [Mensa Actions](#mensa-actions)
  - [getAllMensas](#getallmensas)
  - [getMenuPlan](#getmenuplan)
  - [swipeRight](#swiperight)
  - [swipeLeft](#swipeleft)
  - [gotoDay](#gotoday)
- [Room Search Actions](#room-search-actions)
  - [fetchFreeRoomData](#fetchfreeroomdata)
  - [getFreeRoomsByTime](#getfreeroomsbytime)
  - [changeFloor](#changefloor)
- [Schedule Actions](#schedule-actions)
  - [getSchedule](#getschedule)
  - [swipeRight](#swiperight-1)
  - [swipeLeft](#swipeleft-1)
  - [gotoDay](#gotoday-1)
  - [clearSearch](#clearsearch)
- [VsZhaw Actions](#vszhaw-actions)
  - [getVszhawFeed](#getvszhawfeed)
  - [getVszhawEvents](#getvszhawevents)

## Global Actions

<a name="setCurrentUser"></a>

### setCurrentUser
Dispatches action to set a specific user as the current global user
requries username and type (student, teacher)

**Kind**: global constant  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| type | <code>string</code> | 

<a name="getPossibleNames"></a>

### getPossibleNames
Dispatches action to make API call to fetch all Usernames

**Kind**: global constant  
<a name="toggleDrawer"></a>

### toggleDrawer
Dispatches action to toggle Drawer State in Store

**Kind**: global constant  
<a name="logout"></a>

### logout
Dispatches action to remove current global user and remove View State from DB

**Kind**: global constant  
<a name="changeTheme"></a>

### changeTheme
Dispatches action to set a global theme
requries theme type (darkTheme,lightTheme)

**Kind**: global constant  

| Param | Type |
| --- | --- |
| value | <code>string</code> | 

<a name="setDayView"></a>

### setDayView
Dispatches action to set if dayview or not (=weekview)

**Kind**: global constant  

| Param | Type |
| --- | --- |
| value | <code>boolean</code> | 

<a name="setViewState"></a>

### setViewState
Dispatches action to set current ViewState

**Kind**: global constant  

| Param | Type |
| --- | --- |
| value | <code>number</code> | 

<a name="getViewState"></a>

### getViewState
Dispatches action to read saved ViewSate from idb and sets it as current ViewState

**Kind**: global constant  

## Mensa Actions

<a name="getAllMensas"></a>

### getAllMensas
Dispatches action to make API call to fetch all mensas

**Kind**: global constant  
<a name="getMenuPlan"></a>

### getMenuPlan
Dispatches action to get menuplan for specific facility on specific date

**Kind**: global constant  

| Param | Type |
| --- | --- |
| facilityId | <code>string</code> | 
| facilityName | <code>string</code> | 
| date | <code>Date</code> | 

<a name="swipeRight"></a>

### swipeRight
Dispatches action to perform swipe right

**Kind**: global constant  
<a name="swipeLeft"></a>

### swipeLeft
Dispatches action to perform swipe left

**Kind**: global constant  
<a name="gotoDay"></a>

### gotoDay
Dispatches action to navigate to a specific targetDate

**Kind**: global constant  

| Param | Type |
| --- | --- |
| targetDate | <code>Date</code> | 


## Room Search Actions

<a name="fetchFreeRoomData"></a>

### fetchFreeRoomData
Dispatches action to make API call to fetch free room data

**Kind**: global constant  
<a name="getFreeRoomsByTime"></a>

### getFreeRoomsByTime
Dispatches action to get free rooms by time between parameters for
startTime and endTime

**Kind**: global constant  

| Param | Type |
| --- | --- |
| startTime | <code>string</code> | 
| endTime | <code>string</code> | 

<a name="changeFloor"></a>

### changeFloor
Dispatches action to change selected floor

**Kind**: global constant  

| Param | Type |
| --- | --- |
| selectedFloor | <code>string</code> | 


## Schedule Actions

<a name="getSchedule"></a>

### getSchedule
Dispatches action to get Schedule for user
Differentiates between logged in user and user in search

**Kind**: global constant  

| Param | Type |
| --- | --- |
| route | <code>string</code> | 
| name | <code>string</code> | 
| startDate | <code>string</code> | 

<a name="swipeRight"></a>

### swipeRight
Dispatches action to perform swipe right

**Kind**: global constant  
<a name="swipeLeft"></a>

### swipeLeft
Dispatches action to perform swipe left

**Kind**: global constant  
<a name="gotoDay"></a>

### gotoDay
Dispatches action to set current view day in store

**Kind**: global constant  

| Param | Type |
| --- | --- |
| targetDate | <code>Date</code> | 

<a name="clearSearch"></a>

### clearSearch
Dispatches action to clear current search from store

**Kind**: global constant  

## VsZhaw Actions

<a name="getVszhawFeed"></a>

### getVszhawFeed
Dispatches action to make api call to get vszhaw rss feed

**Kind**: global constant  
<a name="getVszhawEvents"></a>

### getVszhawEvents
Dispatches action to make api request to get next zszhaw event

**Kind**: global constant  
