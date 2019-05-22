# Adapters

## Classes

<dl>
<dt><a href="#GlobalStore">GlobalStore</a></dt>
<dd><p>Global Flux Store</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#FluxAction">FluxAction</a> : <code>Object</code></dt>
<dd><p>A flux action with a type and optional payload</p>
</dd>
</dl>

<a name="GlobalStore"></a>

## GlobalStore
Global Flux Store

**Kind**: global class  

* [GlobalStore](#GlobalStore)
    * [.handleActions(action)](#GlobalStore+handleActions)
    * [.initializeStore()](#GlobalStore+initializeStore)
    * [.setTheme(value)](#GlobalStore+setTheme)
    * [.getUserFromDB()](#GlobalStore+getUserFromDB)
    * [.getThemeFromDB()](#GlobalStore+getThemeFromDB)
    * [.setThemeInDB()](#GlobalStore+setThemeInDB)
    * [.setCurrentUser()](#GlobalStore+setCurrentUser)
    * [.removeCurrentUser()](#GlobalStore+removeCurrentUser)
    * [.setViewStateInDB()](#GlobalStore+setViewStateInDB)
    * [.getViewStateFromDB()](#GlobalStore+getViewStateFromDB)
    * [.removeViewStateFromDB()](#GlobalStore+removeViewStateFromDB)

<a name="GlobalStore+handleActions"></a>

### globalStore.handleActions(action)
Function that is called after action is dispatched
Uses switch to filter actions

**Kind**: instance method of [<code>GlobalStore</code>](#GlobalStore)  

| Param | Type |
| --- | --- |
| action | [<code>FluxAction</code>](#FluxAction) | 

<a name="GlobalStore+initializeStore"></a>

### globalStore.initializeStore()
Function that calls functions that initialize store with info found in idb

**Kind**: instance method of [<code>GlobalStore</code>](#GlobalStore)  
<a name="GlobalStore+setTheme"></a>

### globalStore.setTheme(value)
Function that sets theme in both store and calls for it to be set in idb

**Kind**: instance method of [<code>GlobalStore</code>](#GlobalStore)  

| Param | Type |
| --- | --- |
| value | <code>\*</code> | 

<a name="GlobalStore+getUserFromDB"></a>

### globalStore.getUserFromDB()
Function that uses idbAdapter get user that is saved in idb

**Kind**: instance method of [<code>GlobalStore</code>](#GlobalStore)  
<a name="GlobalStore+getThemeFromDB"></a>

### globalStore.getThemeFromDB()
Function that uses idbAdapter get theme that is saved in idb

**Kind**: instance method of [<code>GlobalStore</code>](#GlobalStore)  
<a name="GlobalStore+setThemeInDB"></a>

### globalStore.setThemeInDB()
Function that uses idbAdapter set theme in idb

**Kind**: instance method of [<code>GlobalStore</code>](#GlobalStore)  
<a name="GlobalStore+setCurrentUser"></a>

### globalStore.setCurrentUser()
Function that uses idbAdapter set user in idb

**Kind**: instance method of [<code>GlobalStore</code>](#GlobalStore)  
<a name="GlobalStore+removeCurrentUser"></a>

### globalStore.removeCurrentUser()
Function that uses idbAdapter remove user in idb

**Kind**: instance method of [<code>GlobalStore</code>](#GlobalStore)  
<a name="GlobalStore+setViewStateInDB"></a>

### globalStore.setViewStateInDB()
Function that uses idbAdapter set ViewState in idb

**Kind**: instance method of [<code>GlobalStore</code>](#GlobalStore)  
<a name="GlobalStore+getViewStateFromDB"></a>

### globalStore.getViewStateFromDB()
Function that uses idbAdapter get ViewState that is saved in idb

**Kind**: instance method of [<code>GlobalStore</code>](#GlobalStore)  
<a name="GlobalStore+removeViewStateFromDB"></a>

### globalStore.removeViewStateFromDB()
Function that uses idbAdapter remove ViewState in idb

**Kind**: instance method of [<code>GlobalStore</code>](#GlobalStore)  
<a name="FluxAction"></a>

## FluxAction : <code>Object</code>
A flux action with a type and optional payload

**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| type | <code>string</code> | 
| [payload] | <code>Object</code> | 


## Classes

<dl>
<dt><a href="#MensaStore">MensaStore</a></dt>
<dd><p>Flux Store MensaStore</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#FluxAction">FluxAction</a> : <code>Object</code></dt>
<dd><p>A flux action with a type and optional payload</p>
</dd>
</dl>

<a name="MensaStore"></a>

## MensaStore
Flux Store MensaStore

**Kind**: global class  

* [MensaStore](#MensaStore)
    * [.handleActions(action)](#MensaStore+handleActions)
    * [.createDisplayWeek(date)](#MensaStore+createDisplayWeek) ⇒ <code>Array.&lt;Date&gt;</code>
    * [.convertSunday(date)](#MensaStore+convertSunday) ⇒ <code>Date</code>
    * [.updateMenu(isNewFacility)](#MensaStore+updateMenu)
    * [.findCurrentMenuDay()](#MensaStore+findCurrentMenuDay) ⇒ <code>Object</code>
    * [.doSwipeLeft()](#MensaStore+doSwipeLeft)
    * [.doSwipeRight()](#MensaStore+doSwipeRight)
    * [.handleError(err)](#MensaStore+handleError)

<a name="MensaStore+handleActions"></a>

### mensaStore.handleActions(action)
Function that is called after action is dispatched
Uses switch to filter actions

**Kind**: instance method of [<code>MensaStore</code>](#MensaStore)  

| Param | Type |
| --- | --- |
| action | [<code>FluxAction</code>](#FluxAction) | 

<a name="MensaStore+createDisplayWeek"></a>

### mensaStore.createDisplayWeek(date) ⇒ <code>Array.&lt;Date&gt;</code>
Creates array with dates for all days of week of displayDay

**Kind**: instance method of [<code>MensaStore</code>](#MensaStore)  
**Returns**: <code>Array.&lt;Date&gt;</code> - weekArray  

| Param | Type |
| --- | --- |
| date | <code>Date</code> | 

<a name="MensaStore+convertSunday"></a>

### mensaStore.convertSunday(date) ⇒ <code>Date</code>
Checks if passed date is a Sunday and converts it to a Monday if true

**Kind**: instance method of [<code>MensaStore</code>](#MensaStore)  
**Returns**: <code>Date</code> - date  

| Param | Type |
| --- | --- |
| date | <code>Date</code> | 

<a name="MensaStore+updateMenu"></a>

### mensaStore.updateMenu(isNewFacility)
Sets currentMenuPlan to menu plan of displayDay

**Kind**: instance method of [<code>MensaStore</code>](#MensaStore)  

| Param | Type |
| --- | --- |
| isNewFacility | <code>boolean</code> | 

<a name="MensaStore+findCurrentMenuDay"></a>

### mensaStore.findCurrentMenuDay() ⇒ <code>Object</code>
Finds and returns menu offered on displayDay

**Kind**: instance method of [<code>MensaStore</code>](#MensaStore)  
**Returns**: <code>Object</code> - currentMenuDay  
<a name="MensaStore+doSwipeLeft"></a>

### mensaStore.doSwipeLeft()
Performs swipe left by subtracting days from displayDay and updating displayWeek

**Kind**: instance method of [<code>MensaStore</code>](#MensaStore)  
<a name="MensaStore+doSwipeRight"></a>

### mensaStore.doSwipeRight()
Performs swipe right by adding days from displayDay and updating displayWeek

**Kind**: instance method of [<code>MensaStore</code>](#MensaStore)  
<a name="MensaStore+handleError"></a>

### mensaStore.handleError(err)
Handles errors

**Kind**: instance method of [<code>MensaStore</code>](#MensaStore)  

| Param | Type |
| --- | --- |
| err | <code>Error</code> | 

<a name="FluxAction"></a>

## FluxAction : <code>Object</code>
A flux action with a type and optional payload

**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| type | <code>string</code> | 
| [payload] | <code>Object</code> | 


## Classes

<dl>
<dt><a href="#RoomSearchStore">RoomSearchStore</a></dt>
<dd><p>Flux Store RoomSearchStore</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#FluxAction">FluxAction</a> : <code>Object</code></dt>
<dd><p>A flux action with a type and optional payload</p>
</dd>
<dt><a href="#FluxAction">FluxAction</a> : <code>Object</code></dt>
<dd><p>A flux action with a type and optional payload</p>
</dd>
<dt><a href="#Slot">Slot</a> : <code>Object</code></dt>
<dd><p>Slot containing startTime and endTime as strings</p>
</dd>
<dt><a href="#Floor">Floor</a> : <code>Object</code></dt>
<dd><p>Floor containing slot and free rooms during that slot</p>
</dd>
</dl>

<a name="RoomSearchStore"></a>

## RoomSearchStore
Flux Store RoomSearchStore

**Kind**: global class  

* [RoomSearchStore](#RoomSearchStore)
    * [.handleActions(action)](#RoomSearchStore+handleActions)
    * [.fetchFreeRoomData()](#RoomSearchStore+fetchFreeRoomData) ⇒ <code>Promise.&lt;Array.&lt;Floor&gt;&gt;</code>
    * [.getCurrentFreeRooms(startTime, endTime, currentFreeRooms)](#RoomSearchStore+getCurrentFreeRooms)
    * [.getCommonElements(array1, array2)](#RoomSearchStore+getCommonElements) ⇒ <code>Array.&lt;string&gt;</code>
    * [.getTimeSlotsBetweenTimes(startTime, endTime)](#RoomSearchStore+getTimeSlotsBetweenTimes) ⇒ <code>Array.&lt;number&gt;</code>
    * [.getBuildingFloors(selectedFloor)](#RoomSearchStore+getBuildingFloors) ⇒ <code>Array.&lt;JSX.Element&gt;</code>
    * [.handleError(err)](#RoomSearchStore+handleError)

<a name="RoomSearchStore+handleActions"></a>

### roomSearchStore.handleActions(action)
Function that is called after action is dispatched
Uses switch to filter actions

**Kind**: instance method of [<code>RoomSearchStore</code>](#RoomSearchStore)  

| Param | Type |
| --- | --- |
| action | [<code>FluxAction</code>](#FluxAction) | 

<a name="RoomSearchStore+fetchFreeRoomData"></a>

### roomSearchStore.fetchFreeRoomData() ⇒ <code>Promise.&lt;Array.&lt;Floor&gt;&gt;</code>
Fetches all available rooms from backend api

**Kind**: instance method of [<code>RoomSearchStore</code>](#RoomSearchStore)  
**Returns**: <code>Promise.&lt;Array.&lt;Floor&gt;&gt;</code> - allRooms  
<a name="RoomSearchStore+getCurrentFreeRooms"></a>

### roomSearchStore.getCurrentFreeRooms(startTime, endTime, currentFreeRooms)
**Kind**: instance method of [<code>RoomSearchStore</code>](#RoomSearchStore)  

| Param | Type |
| --- | --- |
| startTime | <code>string</code> | 
| endTime | <code>string</code> | 
| currentFreeRooms | <code>Array.&lt;string&gt;</code> | 

<a name="RoomSearchStore+getCommonElements"></a>

### roomSearchStore.getCommonElements(array1, array2) ⇒ <code>Array.&lt;string&gt;</code>
Takes two arrays of strings and returns new array with elements
that are in both arrays

**Kind**: instance method of [<code>RoomSearchStore</code>](#RoomSearchStore)  
**Returns**: <code>Array.&lt;string&gt;</code> - filteredArray  

| Param | Type |
| --- | --- |
| array1 | <code>Array.&lt;string&gt;</code> | 
| array2 | <code>Array.&lt;string&gt;</code> | 

<a name="RoomSearchStore+getTimeSlotsBetweenTimes"></a>

### roomSearchStore.getTimeSlotsBetweenTimes(startTime, endTime) ⇒ <code>Array.&lt;number&gt;</code>
Returns all indices of timeslot array that are between startTime and endTime

**Kind**: instance method of [<code>RoomSearchStore</code>](#RoomSearchStore)  
**Returns**: <code>Array.&lt;number&gt;</code> - slotIndices  

| Param | Type |
| --- | --- |
| startTime | <code>string</code> | 
| endTime | <code>string</code> | 

<a name="RoomSearchStore+getBuildingFloors"></a>

### roomSearchStore.getBuildingFloors(selectedFloor) ⇒ <code>Array.&lt;JSX.Element&gt;</code>
Returns all floors that match the building identifier of the selected floor

**Kind**: instance method of [<code>RoomSearchStore</code>](#RoomSearchStore)  
**Returns**: <code>Array.&lt;JSX.Element&gt;</code> - currentBuildingFloors  

| Param | Type |
| --- | --- |
| selectedFloor | <code>string</code> | 

<a name="RoomSearchStore+handleError"></a>

### roomSearchStore.handleError(err)
Handles errors

**Kind**: instance method of [<code>RoomSearchStore</code>](#RoomSearchStore)  

| Param | Type |
| --- | --- |
| err | <code>Error</code> | 

<a name="FluxAction"></a>

## FluxAction : <code>Object</code>
A flux action with a type and optional payload

**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| type | <code>string</code> | 
| [payload] | <code>Object</code> | 

<a name="FluxAction"></a>

## FluxAction : <code>Object</code>
A flux action with a type and optional payload

**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| type | <code>string</code> | 
| [payload] | <code>Object</code> | 

<a name="Slot"></a>

## Slot : <code>Object</code>
Slot containing startTime and endTime as strings

**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| startTime | <code>string</code> | 
| endTime | <code>string</code> | 

<a name="Floor"></a>

## Floor : <code>Object</code>
Floor containing slot and free rooms during that slot

**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| slot | [<code>Slot</code>](#Slot) | 
| rooms | <code>Array.&lt;string&gt;</code> | 


<a name="FluxAction"></a>

## FluxAction : <code>Object</code>
A flux action with a type and optional payload

**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| type | <code>string</code> | 
| [payload] | <code>Object</code> | 


<a name="FluxAction"></a>

## FluxAction : <code>Object</code>
A flux action with a type and optional payload

**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| type | <code>string</code> | 
| [payload] | <code>Object</code> | 

