## Content  <!-- omit in toc -->

- [GlobalStore](#globalstore)
  - [Values](#values)
  - [globalStore.handleActions(action)](#globalstorehandleactionsaction)
  - [globalStore.initializeStore()](#globalstoreinitializestore)
  - [globalStore.setTheme(value)](#globalstoresetthemevalue)
  - [globalStore.getUserFromDB()](#globalstoregetuserfromdb)
  - [globalStore.getThemeFromDB()](#globalstoregetthemefromdb)
  - [globalStore.setThemeInDB()](#globalstoresetthemeindb)
  - [globalStore.setCurrentUser()](#globalstoresetcurrentuser)
  - [globalStore.removeCurrentUser()](#globalstoreremovecurrentuser)
  - [globalStore.setViewStateInDB()](#globalstoresetviewstateindb)
  - [globalStore.getViewStateFromDB()](#globalstoregetviewstatefromdb)
  - [globalStore.removeViewStateFromDB()](#globalstoreremoveviewstatefromdb)
- [MensaStore](#mensastore)
  - [Values](#values-1)
  - [mensaStore.handleActions(action)](#mensastorehandleactionsaction)
  - [mensaStore.createDisplayWeek(date) ⇒ <code>Array.&lt;Date&gt;</code>](#mensastorecreatedisplayweekdate--codearrayltdategtcode)
  - [mensaStore.convertSunday(date) ⇒ <code>Date</code>](#mensastoreconvertsundaydate--codedatecode)
  - [mensaStore.updateMenu(isNewFacility)](#mensastoreupdatemenuisnewfacility)
  - [mensaStore.findCurrentMenuDay() ⇒ <code>Object</code>](#mensastorefindcurrentmenuday--codeobjectcode)
  - [mensaStore.doSwipeLeft()](#mensastoredoswipeleft)
  - [mensaStore.doSwipeRight()](#mensastoredoswiperight)
  - [mensaStore.handleError(err)](#mensastorehandleerrorerr)
- [RoomSearchStore](#roomsearchstore)
  - [Values](#values-2)
  - [roomSearchStore.handleActions(action)](#roomsearchstorehandleactionsaction)
  - [roomSearchStore.fetchFreeRoomData() ⇒ <code>Promise.&lt;Array.&lt;Floor&gt;&gt;</code>](#roomsearchstorefetchfreeroomdata--codepromiseltarrayltfloorgtgtcode)
  - [roomSearchStore.getCurrentFreeRooms(startTime, endTime, currentFreeRooms)](#roomsearchstoregetcurrentfreeroomsstarttime-endtime-currentfreerooms)
  - [roomSearchStore.getCommonElements(array1, array2) ⇒ <code>Array.&lt;string&gt;</code>](#roomsearchstoregetcommonelementsarray1-array2--codearrayltstringgtcode)
  - [roomSearchStore.getTimeSlotsBetweenTimes(startTime, endTime) ⇒ <code>Array.&lt;number&gt;</code>](#roomsearchstoregettimeslotsbetweentimesstarttime-endtime--codearrayltnumbergtcode)
  - [roomSearchStore.getBuildingFloors(selectedFloor) ⇒ <code>Array.&lt;JSX.Element&gt;</code>](#roomsearchstoregetbuildingfloorsselectedfloor--codearrayltjsxelementgtcode)
  - [roomSearchStore.handleError(err)](#roomsearchstorehandleerrorerr)
- [ScheduleStore](#schedulestore)
  - [Values](#values-3)
  - [scheduleStore.initializeStore()](#schedulestoreinitializestore)
  - [scheduleStore.clearStore()](#schedulestoreclearstore)
  - [scheduleStore.createDisplayWeek(date)](#schedulestorecreatedisplayweekdate)
  - [scheduleStore.createDisplayMonth(date)](#schedulestorecreatedisplaymonthdate)
  - [scheduleStore.getCurrentDate()](#schedulestoregetcurrentdate)
  - [scheduleStore.convertSunday(date)](#schedulestoreconvertsundaydate)
  - [scheduleStore.handleActions(action)](#schedulestorehandleactionsaction)
- [VszhawStore](#vszhawstore)
  - [Values](#values-4)
  - [vszhawStore.handleActions(action)](#vszhawstorehandleactionsaction)
- [FluxAction : <code>Object</code>](#fluxaction--codeobjectcode)

## GlobalStore
Global Flux Store

**Kind**: global class  

### Values

| Name | Inital Value |
| --- | --- |
|theme | 'lightTheme'|
|currentUser | ''|
|currentUserType | ''|
|possibleNames | []|
|possibleLoginNames | []|
|drawerOpen | false|
|isDayView | true|
|viewState | 0|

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



<a name="MensaStore"></a>

## MensaStore
Flux Store MensaStore

**Kind**: global class  

### Values
| Name | Inital Value |
| --- | --- |
|allMensas | []|
|selectedMensaId | ''|
|selectedMensaName | ''|
|currentMenuPlan | null|
|currentMenuDay | null|
|currentDate | new Date()|
|displayDay | this.currentDate|
|displayStartOfWeek | startOfWeek(this.displayDay)|
|displayWeek | this.createDisplayWeek(this.displayDay)|
|emptyMenuMessage | ''|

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

<a name="RoomSearchStore"></a>

## RoomSearchStore
Flux Store RoomSearchStore

**Kind**: global class  

### Values
| Name | Inital Value |
| --- | --- |
|allRooms | []|
|currentFreeRooms | []|
|currentBuildingFloors | []|
|currentFloor | 'SOE'|
|allFloors | {SOE: SOE,TB2: TB2,TB3: TB3,TB4: TB4,TB5: TB5,TB6: TB6,TE2: TE2,TE3: TE3,TE4: TE4,TE5: TE5,TE6: TE6,TH2: TH2,TH3: TH3,TH4: TH4,TH5: TH5,TL2: TL2,TL3: TL3,TL4: TL4,TP2: TP2,TP4: TP4}|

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

<a name="ScheduleStore"></a>

## ScheduleStore
Schedule Flux Store

**Kind**: global class

### Values
| Name | Inital Value |
| --- | --- |
|currentAction|''|
|currentDate|this.getCurrentDate()|
|slots|defaultSlots|
|displayDay|this.currentDate|
|displayWeek|this.createDisplayWeek(this.displayDay)|
|displayMonth|this.createDisplayMonth(this.displayDay)|
|currentSearch|''|
|schedule|null|
|scheduleForCurrentUser|null|
|scheduleForSearchUser|null|

<a name="ScheduleStore+initializeStore"></a>

### scheduleStore.initializeStore()
Functions sets default values for variables

**Kind**: instance method of [<code>ScheduleStore</code>](#ScheduleStore)
<a name="ScheduleStore+clearStore"></a>

### scheduleStore.clearStore()
Functions resets all variables in store

**Kind**: instance method of [<code>ScheduleStore</code>](#ScheduleStore)
<a name="ScheduleStore+createDisplayWeek"></a>

### scheduleStore.createDisplayWeek(date)
Function that creates array for the week of the given date

**Kind**: instance method of [<code>ScheduleStore</code>](#ScheduleStore)

| Param | Type |
| --- | --- |
| date | <code>\*</code> |

<a name="ScheduleStore+createDisplayMonth"></a>

### scheduleStore.createDisplayMonth(date)
Function that creates array for the month of the given date

**Kind**: instance method of [<code>ScheduleStore</code>](#ScheduleStore)

| Param | Type |
| --- | --- |
| date | <code>\*</code> |

<a name="ScheduleStore+getCurrentDate"></a>

### scheduleStore.getCurrentDate()
Function that return the current day unless its a sunday (by using convertSunday)

**Kind**: instance method of [<code>ScheduleStore</code>](#ScheduleStore)
<a name="ScheduleStore+convertSunday"></a>

### scheduleStore.convertSunday(date)
Function that returns current day unless is Sunday, then return Monday after

**Kind**: instance method of [<code>ScheduleStore</code>](#ScheduleStore)

| Param | Type |
| --- | --- |
| date | <code>Date</code> |

<a name="ScheduleStore+handleActions"></a>

### scheduleStore.handleActions(action)
Function that is called after action is dispatched
Uses switch to filter actions

**Kind**: instance method of [<code>ScheduleStore</code>](#ScheduleStore)

| Param | Type |
| --- | --- |
| action | [<code>FluxAction</code>](#FluxAction) |

## VszhawStore
Vszhaw Flux Store

**Kind**: global class

### Values
| Name | Inital Value |
| --- | --- |
|feed|''|
|events|[]|
<a name="VszhawStore+handleActions"></a>

### vszhawStore.handleActions(action)
Function that is called after action is dispatched
Uses switch to filter actions

**Kind**: instance method of [<code>VszhawStore</code>](#VszhawStore)

| Param | Type |
| --- | --- |
| action | [<code>FluxAction</code>](#FluxAction) |

<a name="FluxAction"></a>

## FluxAction : <code>Object</code>
A flux action with a type and optional payload

**Kind**: global typedef
**Properties**

| Name | Type |
| --- | --- |
| type | <code>string</code> |
| [payload] | <code>Object</code> |