## Content  <!-- omit in toc -->

- [AppBarContainer ⇐ <code>Component</code>](#appbarcontainer--codecomponentcode)
  - [appBarContainer.toggleDrawer](#appbarcontainertoggledrawer)
- [BottomNavContainer ⇐ <code>Component</code>](#bottomnavcontainer--codecomponentcode)
  - [new BottomNavContainer()](#new-bottomnavcontainer)
  - [BottomNavContainer.updateViewState](#bottomnavcontainerupdateviewstate)
- [DrawerContainer ⇐ <code>Component</code>](#drawercontainer--codecomponentcode)
  - [new DrawerContainer()](#new-drawercontainer)
  - [DrawerContainer.toggleDrawer](#drawercontainertoggledrawer)
  - [DrawerContainer.handleDrawer](#drawercontainerhandledrawer)
- [DrawerNav ⇐ <code>Component</code>](#drawernav--codecomponentcode)
  - [new DrawerNav()](#new-drawernav)
- [DrawerOptions ⇐ <code>Component</code>](#draweroptions--codecomponentcode)
  - [new DrawerOptions()](#new-draweroptions)
  - [DrawerOptions.logout](#draweroptionslogout)
  - [DrawerOptions.handleThemeSwitchChange](#draweroptionshandlethemeswitchchange)
  - [DrawerOptions.handleThemeChanged](#draweroptionshandlethemechanged)
  - [DrawerOptions.handleViewChanged](#draweroptionshandleviewchanged)
  - [DrawerOptions.handleViewSwitchChange](#draweroptionshandleviewswitchchange)
- [LoginContainer ⇐ <code>Component</code>](#logincontainer--codecomponentcode)
  - [new LoginContainer()](#new-logincontainer)
  - [LoginContainer.login](#logincontainerlogin)
  - [LoginContainer.getCurrentViewPath](#logincontainergetcurrentviewpath)
- [LoginSearch ⇐ <code>Component</code>](#loginsearch--codecomponentcode)
  - [new LoginSearch()](#new-loginsearch)
  - [loginSearch.componentDidMount()](#loginsearchcomponentdidmount)
  - [LoginSearch.loadPossibleNames](#loginsearchloadpossiblenames)
  - [LoginSearch.refreshPossibleLoginNames](#loginsearchrefreshpossibleloginnames)
  - [LoginSearch.handleSuggestionsFetchRequested](#loginsearchhandlesuggestionsfetchrequested)
  - [LoginSearch.handleSuggestionsClearRequested](#loginsearchhandlesuggestionsclearrequested)
  - [LoginSearch.handleChange](#loginsearchhandlechange)
  - [LoginSearch.handleKeyDown](#loginsearchhandlekeydown)
  - [LoginSearch.loginUser](#loginsearchloginuser)
  - [LoginSearch.getSuggestions](#loginsearchgetsuggestions)
  - [LoginSearch.getSuggestionValue](#loginsearchgetsuggestionvalue)
  - [LoginSearch.onSuggestionSelected](#loginsearchonsuggestionselected)
- [MensaContainer ⇐ <code>Component</code>](#mensacontainer--codecomponentcode)
  - [new MensaContainer()](#new-mensacontainer)
  - [MensaContainer.onSwipeStart](#mensacontaineronswipestart)
  - [MensaContainer.onSwipeMove](#mensacontaineronswipemove)
  - [MensaContainer.onSwipeEnd](#mensacontaineronswipeend)
- [MensaContextMenu ⇐ <code>Component</code>](#mensacontextmenu--codecomponentcode)
  - [new MensaContextMenu()](#new-mensacontextmenu)
  - [MensaContextMenu.handleMensasLoaded](#mensacontextmenuhandlemensasloaded)
  - [MensaContextMenu.handleClick](#mensacontextmenuhandleclick)
  - [MensaContextMenu.handleClose](#mensacontextmenuhandleclose)
  - [MensaContextMenu.getMenuPlan](#mensacontextmenugetmenuplan)
  - [MensaContextMenu.handleGoToTodayClick](#mensacontextmenuhandlegototodayclick)
- [MensaNavigationWeek ⇐ <code>Component</code>](#mensanavigationweek--codecomponentcode)
  - [new MensaNavigationWeek()](#new-mensanavigationweek)
  - [MensaNavigationWeek.refreshNavigation](#mensanavigationweekrefreshnavigation)
  - [MensaNavigationWeek.handleDateClick](#mensanavigationweekhandledateclick)
  - [MensaNavigationWeek.handleWeekBackClick](#mensanavigationweekhandleweekbackclick)
  - [MensaNavigationWeek.handleWeekForwardClick](#mensanavigationweekhandleweekforwardclick)
- [MenuPlan ⇐ <code>Component</code>](#menuplan--codecomponentcode)
  - [new MenuPlan()](#new-menuplan)
  - [MenuPlan.handleMenuPlanChanged](#menuplanhandlemenuplanchanged)
- [NotFoundContainer ⇐ <code>Component</code>](#notfoundcontainer--codecomponentcode)
  - [new NotFoundContainer()](#new-notfoundcontainer)
- [RoomSearchContainer ⇐ <code>Component</code>](#roomsearchcontainer--codecomponentcode)
  - [new RoomSearchContainer()](#new-roomsearchcontainer)
  - [RoomSearchContainer.setFreeRooms](#roomsearchcontainersetfreerooms)
  - [RoomSearchContainer.setFloor](#roomsearchcontainersetfloor)
  - [RoomSearchContainer.setRoomBackground](#roomsearchcontainersetroombackground)
  - [RoomSearchContainer.handleSearchClick](#roomsearchcontainerhandlesearchclick)
  - [RoomSearchContainer.handleTimeChange](#roomsearchcontainerhandletimechange)
  - [RoomSearchContainer.handleFloorClick](#roomsearchcontainerhandlefloorclick)
- [Schedule ⇐ <code>Component</code>](#schedule--codecomponentcode)
  - [new Schedule()](#new-schedule)
  - [Schedule.toggleMonthView](#scheduletogglemonthview)
  - [Schedule.handleView](#schedulehandleview)
  - [Schedule.onSwipeStart](#scheduleonswipestart)
  - [Schedule.onSwipeMove](#scheduleonswipemove)
  - [Schedule.onSwipeEnd](#scheduleonswipeend)
- [EventDetailDialog ⇐ <code>Component</code>](#eventdetaildialog--codecomponentcode)
  - [new EventDetailDialog()](#new-eventdetaildialog)
- [LessonDay ⇐ <code>Component</code>](#lessonday--codecomponentcode)
  - [new LessonDay()](#new-lessonday)
  - [lessonDay.startTimer()](#lessondaystarttimer)
  - [lessonDay.stopTimer()](#lessondaystoptimer)
  - [LessonDay.setEvents](#lessondaysetevents)
  - [LessonDay.refreshSchedule](#lessondayrefreshschedule)
  - [LessonDay.getTimeSlot](#lessondaygettimeslot)
  - [LessonDay.handleEventClick](#lessondayhandleeventclick)
  - [LessonDay.handleCloseEventDetails](#lessondayhandlecloseeventdetails)
  - [LessonDay.getWeekKey](#lessondaygetweekkey)
  - [LessonDay.getDayKey](#lessondaygetdaykey)
  - [LessonDay.checkForVszhawEvent](#lessondaycheckforvszhawevent)
- [LessonWeek ⇐ <code>Component</code>](#lessonweek--codecomponentcode)
  - [new LessonWeek()](#new-lessonweek)
  - [lessonWeek.startTimer()](#lessonweekstarttimer)
  - [lessonWeek.stopTimer()](#lessonweekstoptimer)
  - [LessonWeek.setEvents](#lessonweeksetevents)
  - [LessonWeek.refreshSchedule](#lessonweekrefreshschedule)
  - [LessonWeek.getTimeSlot](#lessonweekgettimeslot)
  - [LessonWeek.handleEventClick](#lessonweekhandleeventclick)
  - [LessonWeek.handleCloseEventDetails](#lessonweekhandlecloseeventdetails)
  - [LessonWeek.getWeekKey](#lessonweekgetweekkey)
  - [LessonWeek.checkForVszhawEvent](#lessonweekcheckforvszhawevent)
- [NavigationWeek ⇐ <code>Component</code>](#navigationweek--codecomponentcode)
  - [new NavigationWeek()](#new-navigationweek)
  - [NavigationWeek.refreshNavigation](#navigationweekrefreshnavigation)
  - [NavigationWeek.handleDateClick](#navigationweekhandledateclick)
  - [NavigationWeek.handleWeekBackClick](#navigationweekhandleweekbackclick)
  - [NavigationWeek.handleWeekForwardClick](#navigationweekhandleweekforwardclick)
- [ScheduleContextMenu ⇐ <code>Component</code>](#schedulecontextmenu--codecomponentcode)
  - [new ScheduleContextMenu()](#new-schedulecontextmenu)
  - [ScheduleContextMenu.refreshState](#schedulecontextmenurefreshstate)
  - [ScheduleContextMenu.handleGoToTodayClick](#schedulecontextmenuhandlegototodayclick)
  - [ScheduleContextMenu.handleOpen](#schedulecontextmenuhandleopen)
  - [ScheduleContextMenu.handleClose](#schedulecontextmenuhandleclose)
  - [ScheduleContextMenu.handleClearSearch](#schedulecontextmenuhandleclearsearch)
  - [ScheduleContextMenu.refreshPossibleNames](#schedulecontextmenurefreshpossiblenames)
  - [ScheduleContextMenu.handleSuggestionsFetchRequested](#schedulecontextmenuhandlesuggestionsfetchrequested)
  - [ScheduleContextMenu.handleSuggestionsClearRequested](#schedulecontextmenuhandlesuggestionsclearrequested)
  - [ScheduleContextMenu.handleChange](#schedulecontextmenuhandlechange)
  - [ScheduleContextMenu.handleKeyDown](#schedulecontextmenuhandlekeydown)
  - [ScheduleContextMenu.handleSearch](#schedulecontextmenuhandlesearch)
  - [ScheduleContextMenu.getSuggestions](#schedulecontextmenugetsuggestions)
  - [ScheduleContextMenu.getSuggestionValue](#schedulecontextmenugetsuggestionvalue)
  - [ScheduleContextMenu.onSuggestionSelected](#schedulecontextmenuonsuggestionselected)
- [VszhawEvent ⇐ <code>Component</code>](#vszhawevent--codecomponentcode)
  - [new VszhawEvent()](#new-vszhawevent)
  - [VszhawEvent.gotoLink](#vszhaweventgotolink)

<a name="AppBarContainer"></a>

## AppBarContainer ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

AppBar Component. Styled in Material design.
Can be passed children that will desplayed in bar.

<a name="AppBarContainer+toggleDrawer"></a>

### appBarContainer.toggleDrawer
State of Drawer

**Kind**: instance property of [<code>AppBarContainer</code>](#AppBarContainer)  

<a name="BottomNavContainer"></a>

## BottomNavContainer ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [BottomNavContainer](#BottomNavContainer) ⇐ <code>Component</code>
    * [new BottomNavContainer()](#new_BottomNavContainer_new)
    * [.updateViewState](#BottomNavContainer.updateViewState)

<a name="new_BottomNavContainer_new"></a>

### new BottomNavContainer()
Bottom App Drawer/ Navigation Component.
Uses React router to switch between Components, by pushing Components to history.
Styled in material design.
Contains Material Icons that can be found in the assets folder.

<a name="BottomNavContainer.updateViewState"></a>

### BottomNavContainer.updateViewState
Function that pushes view to history so Components can be changed using react router

**Kind**: static property of [<code>BottomNavContainer</code>](#BottomNavContainer)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>event</code> |  |
| value | <code>number</code> | (name of new Component) |


<a name="DrawerContainer"></a>

## DrawerContainer ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [DrawerContainer](#DrawerContainer) ⇐ <code>Component</code>
    * [new DrawerContainer()](#new_DrawerContainer_new)
    * [.toggleDrawer](#DrawerContainer.toggleDrawer)
    * [.handleDrawer](#DrawerContainer.handleDrawer)

<a name="new_DrawerContainer_new"></a>

### new DrawerContainer()
Drawer Component.

Floats to the right.
Is hidden on Mobile and fixed on lager Screens.

<a name="DrawerContainer.toggleDrawer"></a>

### DrawerContainer.toggleDrawer
Function that calls action to open/close drawer state

**Kind**: static property of [<code>DrawerContainer</code>](#DrawerContainer)  
<a name="DrawerContainer.handleDrawer"></a>

### DrawerContainer.handleDrawer
Function that is called when store changes.
Sets local drawerOpen state to match store drawerOpen state.

**Kind**: static property of [<code>DrawerContainer</code>](#DrawerContainer)  

<a name="DrawerNav"></a>

## DrawerNav ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  
<a name="new_DrawerNav_new"></a>

### new DrawerNav()
DrawerNav Component

Navigation bar in Drawer.
Contains all the links to the links to the different Views.
Replaces BottomNav on Desktop.


<a name="DrawerOptions"></a>

## DrawerOptions ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [DrawerOptions](#DrawerOptions) ⇐ <code>Component</code>
    * [new DrawerOptions()](#new_DrawerOptions_new)
    * [.logout](#DrawerOptions.logout)
    * [.handleThemeSwitchChange](#DrawerOptions.handleThemeSwitchChange)
    * [.handleThemeChanged](#DrawerOptions.handleThemeChanged)
    * [.handleViewChanged](#DrawerOptions.handleViewChanged)
    * [.handleViewSwitchChange](#DrawerOptions.handleViewSwitchChange)

<a name="new_DrawerOptions_new"></a>

### new DrawerOptions()
Drawer Option Component

Contains to option switches.
Day/Week view. Dark/Light Mode.
Contains Logout Button.

<a name="DrawerOptions.logout"></a>

### DrawerOptions.logout
Function that call Action logout user.

**Kind**: static property of [<code>DrawerOptions</code>](#DrawerOptions)  
<a name="DrawerOptions.handleThemeSwitchChange"></a>

### DrawerOptions.handleThemeSwitchChange
Function that is called on when Theme Switch changes.
Calls action to set state in Global Store.

**Kind**: static property of [<code>DrawerOptions</code>](#DrawerOptions)  
<a name="DrawerOptions.handleThemeChanged"></a>

### DrawerOptions.handleThemeChanged
Function that is called when store changes.
Sets local themeSwitch state to match store theme state.

**Kind**: static property of [<code>DrawerOptions</code>](#DrawerOptions)  
<a name="DrawerOptions.handleViewChanged"></a>

### DrawerOptions.handleViewChanged
Function that is called when store changes.
Sets local viewSwitch state to match store isDayView state.

**Kind**: static property of [<code>DrawerOptions</code>](#DrawerOptions)  
<a name="DrawerOptions.handleViewSwitchChange"></a>

### DrawerOptions.handleViewSwitchChange
Function that is called on when Day/Week view Switch changes.
Calls action to set state in global Store.

**Kind**: static property of [<code>DrawerOptions</code>](#DrawerOptions)  

<a name="LoginContainer"></a>

## LoginContainer ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [LoginContainer](#LoginContainer) ⇐ <code>Component</code>
    * [new LoginContainer()](#new_LoginContainer_new)
    * [.login](#LoginContainer.login)
    * [.getCurrentViewPath](#LoginContainer.getCurrentViewPath)

<a name="new_LoginContainer_new"></a>

### new LoginContainer()
Login Component.
Login page shown to users that are not loggin.

<a name="LoginContainer.login"></a>

### LoginContainer.login
Function called when store changes
Set local state redirectToPreviousRoute to true.
This allows user to be redirected to next Component.

**Kind**: static property of [<code>LoginContainer</code>](#LoginContainer)  
<a name="LoginContainer.getCurrentViewPath"></a>

### LoginContainer.getCurrentViewPath
Function that pushes view to history so Components can be changed using react router.

**Kind**: static property of [<code>LoginContainer</code>](#LoginContainer)  


<a name="LoginSearch"></a>

## LoginSearch ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [LoginSearch](#LoginSearch) ⇐ <code>Component</code>
    * [new LoginSearch()](#new_LoginSearch_new)
    * _instance_
        * [.componentDidMount()](#LoginSearch+componentDidMount)
    * _static_
        * [.loadPossibleNames](#LoginSearch.loadPossibleNames)
        * [.refreshPossibleLoginNames](#LoginSearch.refreshPossibleLoginNames)
        * [.handleSuggestionsFetchRequested](#LoginSearch.handleSuggestionsFetchRequested)
        * [.handleSuggestionsClearRequested](#LoginSearch.handleSuggestionsClearRequested)
        * [.handleChange](#LoginSearch.handleChange)
        * [.handleKeyDown](#LoginSearch.handleKeyDown)
        * [.loginUser](#LoginSearch.loginUser)
        * [.getSuggestions](#LoginSearch.getSuggestions)
        * [.getSuggestionValue](#LoginSearch.getSuggestionValue)
        * [.onSuggestionSelected](#LoginSearch.onSuggestionSelected)

<a name="new_LoginSearch_new"></a>

### new LoginSearch()
Login Search Component.

Maintains a list of all the possible User names.
Filters list when user types.
Login User and forwards to next Component.
Chooses top name in list on enter press.

<a name="LoginSearch+componentDidMount"></a>

### loginSearch.componentDidMount()
componentDidMount Function is called when the component is finished rendering.
loadPossibleNames Function is called form this function, so that the possible username list is ready for the users when they start typing.

**Kind**: instance method of [<code>LoginSearch</code>](#LoginSearch)  
<a name="LoginSearch.loadPossibleNames"></a>

### LoginSearch.loadPossibleNames
Function calls for possible usernames to be called, if store does not contain names yet.

If store does contain names it set loadingPossibleNames state to false, so that the Autosuggest component is shown and not the 3 dots.

**Kind**: static property of [<code>LoginSearch</code>](#LoginSearch)  
<a name="LoginSearch.refreshPossibleLoginNames"></a>

### LoginSearch.refreshPossibleLoginNames
Function that is called when store changes.
Sets local possibleLoginNames state to match store possibleLoginNames state.

Set loadingPossibleNames state to false, so that the Autosuggest component is shown and no longer the 3 dots.

**Kind**: static property of [<code>LoginSearch</code>](#LoginSearch)  
<a name="LoginSearch.handleSuggestionsFetchRequested"></a>

### LoginSearch.handleSuggestionsFetchRequested
Function that is called when store changes.
Set local suggestions state by calling getSuggestions function.

**Kind**: static property of [<code>LoginSearch</code>](#LoginSearch)  
<a name="LoginSearch.handleSuggestionsClearRequested"></a>

### LoginSearch.handleSuggestionsClearRequested
Function that clears local suggestions state.
Called on Autosuggest onSuggestionsClearRequested.

**Kind**: static property of [<code>LoginSearch</code>](#LoginSearch)  
<a name="LoginSearch.handleChange"></a>

### LoginSearch.handleChange
Function called on Autosuggest component cahnge.

sets local value state to match Autosuggest value.

**Kind**: static property of [<code>LoginSearch</code>](#LoginSearch)  
<a name="LoginSearch.handleKeyDown"></a>

### LoginSearch.handleKeyDown
Function called on every key press in Autosuggest.
Checks if key press was enter.
If enter was pressed it sets the user using loginUser function.

**Kind**: static property of [<code>LoginSearch</code>](#LoginSearch)  

| Param | Type |
| --- | --- |
| event | <code>event</code> | 

<a name="LoginSearch.loginUser"></a>

### LoginSearch.loginUser
Function called to to login user.
Sets current user by calling setCurrentUser action.
Gets user schedule using getSchedule action.

**Kind**: static property of [<code>LoginSearch</code>](#LoginSearch)  

| Param | Type |
| --- | --- |
| user | [<code>User</code>](#User) | 

<a name="LoginSearch.getSuggestions"></a>

### LoginSearch.getSuggestions
Function filters possibleLoginNames with input.
Returns list of names.

**Kind**: static property of [<code>LoginSearch</code>](#LoginSearch)  

| Param | Type |
| --- | --- |
| value | <code>string</code> | 

<a name="LoginSearch.getSuggestionValue"></a>

### LoginSearch.getSuggestionValue
Function called by Autosuggest.
return suggestion.

**Kind**: static property of [<code>LoginSearch</code>](#LoginSearch)  
<a name="LoginSearch.onSuggestionSelected"></a>

### LoginSearch.onSuggestionSelected
Function called by Autosuggest on list element selection.
Login user using loginUser.

**Kind**: static property of [<code>LoginSearch</code>](#LoginSearch)

<a name="MensaContainer"></a>

## MensaContainer ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [MensaContainer](#MensaContainer) ⇐ <code>Component</code>
    * [new MensaContainer()](#new_MensaContainer_new)
    * [.onSwipeStart](#MensaContainer.onSwipeStart)
    * [.onSwipeMove](#MensaContainer.onSwipeMove)
    * [.onSwipeEnd](#MensaContainer.onSwipeEnd)

<a name="new_MensaContainer_new"></a>

### new MensaContainer()
Mensa Container Component.
Mensa Page. Displays Mensa Info.

<a name="MensaContainer.onSwipeStart"></a>

### MensaContainer.onSwipeStart
Function that sets local swipeInX state to.
Used to swipe.

**Kind**: static property of [<code>MensaContainer</code>](#MensaContainer)  
<a name="MensaContainer.onSwipeMove"></a>

### MensaContainer.onSwipeMove
Function that sets local swipeInX state.
Used to swipe.

**Kind**: static property of [<code>MensaContainer</code>](#MensaContainer)  
<a name="MensaContainer.onSwipeEnd"></a>

### MensaContainer.onSwipeEnd
Function that swipes by calling swipeRight or swipeLeft action.
Uses local swipeInX state to decided if the user is swiping left or right.

**Kind**: static property of [<code>MensaContainer</code>](#MensaContainer)  

<a name="MensaContextMenu"></a>

## MensaContextMenu ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [MensaContextMenu](#MensaContextMenu) ⇐ <code>Component</code>
    * [new MensaContextMenu()](#new_MensaContextMenu_new)
    * [.handleMensasLoaded](#MensaContextMenu.handleMensasLoaded)
    * [.handleClick](#MensaContextMenu.handleClick)
    * [.handleClose](#MensaContextMenu.handleClose)
    * [.getMenuPlan](#MensaContextMenu.getMenuPlan)
    * [.handleGoToTodayClick](#MensaContextMenu.handleGoToTodayClick)

<a name="new_MensaContextMenu_new"></a>

### new MensaContextMenu()
Mensa Context Menu Component
Contains the Mensa Elements that need to be passed to AppBar
Go to today button
Select Mensa button

<a name="MensaContextMenu.handleMensasLoaded"></a>

### MensaContextMenu.handleMensasLoaded
Function called when store changes.
List of Mensas is readay and list can be stored in local state.
Local selectedMensaName state is set.

**Kind**: static property of [<code>MensaContextMenu</code>](#MensaContextMenu)  
<a name="MensaContextMenu.handleClick"></a>

### MensaContextMenu.handleClick
Function that sets local anchorEl state to selected value

**Kind**: static property of [<code>MensaContextMenu</code>](#MensaContextMenu)  
<a name="MensaContextMenu.handleClose"></a>

### MensaContextMenu.handleClose
Function that sets local anchorEl state back to null

**Kind**: static property of [<code>MensaContextMenu</code>](#MensaContextMenu)  
<a name="MensaContextMenu.getMenuPlan"></a>

### MensaContextMenu.getMenuPlan
Function that prevents the default behavior of an element, gets Menu plan for the selected Mensa using getMenuPlan action and sets local selectedMensaName state to the selected mensa and the anchorEl state to null.

**Kind**: static property of [<code>MensaContextMenu</code>](#MensaContextMenu)  

| Param | Type |
| --- | --- |
| params | [<code>Params</code>](#Params) | 

<a name="MensaContextMenu.handleGoToTodayClick"></a>

### MensaContextMenu.handleGoToTodayClick
Function that prevents the default behavior of an element and uses the gotoDay action to go to current day.

**Kind**: static property of [<code>MensaContextMenu</code>](#MensaContextMenu)

<a name="MensaNavigationWeek"></a>

## MensaNavigationWeek ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [MensaNavigationWeek](#MensaNavigationWeek) ⇐ <code>Component</code>
    * [new MensaNavigationWeek()](#new_MensaNavigationWeek_new)
    * [.refreshNavigation](#MensaNavigationWeek.refreshNavigation)
    * [.handleDateClick](#MensaNavigationWeek.handleDateClick)
    * [.handleWeekBackClick](#MensaNavigationWeek.handleWeekBackClick)
    * [.handleWeekForwardClick](#MensaNavigationWeek.handleWeekForwardClick)

<a name="new_MensaNavigationWeek_new"></a>

### new MensaNavigationWeek()
Mensa Navigation Week Component.
Navigation bar with the days of the week.
Used to switch between days.

<a name="MensaNavigationWeek.refreshNavigation"></a>

### MensaNavigationWeek.refreshNavigation
Function called when store changes.
Sets local displayDay and displayWeek state to match store states.

**Kind**: static property of [<code>MensaNavigationWeek</code>](#MensaNavigationWeek)  
<a name="MensaNavigationWeek.handleDateClick"></a>

### MensaNavigationWeek.handleDateClick
Function that changes day by calling gotoDay action.

**Kind**: static property of [<code>MensaNavigationWeek</code>](#MensaNavigationWeek)  
<a name="MensaNavigationWeek.handleWeekBackClick"></a>

### MensaNavigationWeek.handleWeekBackClick
Function that  changes day by calling gotoDay action.
Before calling gotoDay it subtracts a week from the current date.

**Kind**: static property of [<code>MensaNavigationWeek</code>](#MensaNavigationWeek)  
<a name="MensaNavigationWeek.handleWeekForwardClick"></a>

### MensaNavigationWeek.handleWeekForwardClick
Function that  changes day by calling gotoDay action.
Before calling gotoDay it adds a week from the current date.

**Kind**: static property of [<code>MensaNavigationWeek</code>](#MensaNavigationWeek)  

<a name="MenuPlan"></a>

## MenuPlan ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [MenuPlan](#MenuPlan) ⇐ <code>Component</code>
    * [new MenuPlan()](#new_MenuPlan_new)
    * [.handleMenuPlanChanged](#MenuPlan.handleMenuPlanChanged)

<a name="new_MenuPlan_new"></a>

### new MenuPlan()
Menu Plan Component.
List of the Meals for Selected Mensa on selected day.

<a name="MenuPlan.handleMenuPlanChanged"></a>

### MenuPlan.handleMenuPlanChanged
Function called when store changes.
Sets local currentMenuDay, emptyMenuMessage and selectedMensaName state to match store.

**Kind**: static property of [<code>MenuPlan</code>](#MenuPlan)  

<a name="NotFoundContainer"></a>

## NotFoundContainer ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  
<a name="new_NotFoundContainer_new"></a>

### new NotFoundContainer()
Not Found Container Component
404 page


<a name="RoomSearchContainer"></a>

## RoomSearchContainer ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [RoomSearchContainer](#RoomSearchContainer) ⇐ <code>Component</code>
    * [new RoomSearchContainer()](#new_RoomSearchContainer_new)
    * [.setFreeRooms](#RoomSearchContainer.setFreeRooms)
    * [.setFloor](#RoomSearchContainer.setFloor)
    * [.setRoomBackground](#RoomSearchContainer.setRoomBackground)
    * [.handleSearchClick](#RoomSearchContainer.handleSearchClick)
    * [.handleTimeChange](#RoomSearchContainer.handleTimeChange)
    * [.handleFloorClick](#RoomSearchContainer.handleFloorClick)

<a name="new_RoomSearchContainer_new"></a>

### new RoomSearchContainer()
Room Search Container Component
Shows all free rooms for current day.

Time slot can be selected and then rooms that are free for duration of full time are shown.
Free rooms have a colored background.

<a name="RoomSearchContainer.setFreeRooms"></a>

### RoomSearchContainer.setFreeRooms
Function called when store changes.
Sets local currentFreeRooms state to match store currentFreeRooms state.
Sets background of free rooms using setRoomBackground

**Kind**: static property of [<code>RoomSearchContainer</code>](#RoomSearchContainer)  
<a name="RoomSearchContainer.setFloor"></a>

### RoomSearchContainer.setFloor
Function called when store changes.
Sets local currentFreeRooms, currentFloor and currentBuildingFloors state to match store.
Sets background of free rooms using setRoomBackground

**Kind**: static property of [<code>RoomSearchContainer</code>](#RoomSearchContainer)  
<a name="RoomSearchContainer.setRoomBackground"></a>

### RoomSearchContainer.setRoomBackground
Function that sets the state for rooms/floors that should have a colored background.

**Kind**: static property of [<code>RoomSearchContainer</code>](#RoomSearchContainer)  
<a name="RoomSearchContainer.handleSearchClick"></a>

### RoomSearchContainer.handleSearchClick
Function that gets free rooms for a given time slot using getFreeRoomsByTime action.
Uses local startTime and endTime state as time slot

**Kind**: static property of [<code>RoomSearchContainer</code>](#RoomSearchContainer)  
<a name="RoomSearchContainer.handleTimeChange"></a>

### RoomSearchContainer.handleTimeChange
Functions that sets times on change.
Set local startTime, startTimeIndex, endTime and endTimeIndex state.
Makes sure end time is after start time.

**Kind**: static property of [<code>RoomSearchContainer</code>](#RoomSearchContainer)  
<a name="RoomSearchContainer.handleFloorClick"></a>

### RoomSearchContainer.handleFloorClick
Function changes floor on changeFloor action.

**Kind**: static property of [<code>RoomSearchContainer</code>](#RoomSearchContainer)  

<a name="Schedule"></a>

## Schedule ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [Schedule](#Schedule) ⇐ <code>Component</code>
    * [new Schedule()](#new_Schedule_new)
    * [.toggleMonthView](#Schedule.toggleMonthView)
    * [.handleView](#Schedule.handleView)
    * [.onSwipeStart](#Schedule.onSwipeStart)
    * [.onSwipeMove](#Schedule.onSwipeMove)
    * [.onSwipeEnd](#Schedule.onSwipeEnd)

<a name="new_Schedule_new"></a>

### new Schedule()
Schedule Component
Displays the schedule for the current user.
User can swipe between days/weeks.

<a name="Schedule.toggleMonthView"></a>

### Schedule.toggleMonthView
Function that toggles local isOpen state.

**Kind**: static property of [<code>Schedule</code>](#Schedule)  
<a name="Schedule.handleView"></a>

### Schedule.handleView
Function that is called when store changes.
Sets local isDayView to match store.

**Kind**: static property of [<code>Schedule</code>](#Schedule)  
<a name="Schedule.onSwipeStart"></a>

### Schedule.onSwipeStart
Function that sets local swipeInX state to 0.
Used to swipe.

**Kind**: static property of [<code>Schedule</code>](#Schedule)  
<a name="Schedule.onSwipeMove"></a>

### Schedule.onSwipeMove
Function that sets local swipeInX state.
Used to swipe.

**Kind**: static property of [<code>Schedule</code>](#Schedule)  
<a name="Schedule.onSwipeEnd"></a>

### Schedule.onSwipeEnd
Function that sets local swipeInX state.
Used to swipe.

**Kind**: static property of [<code>Schedule</code>](#Schedule)  

<a name="EventDetailDialog"></a>

## EventDetailDialog ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  
<a name="new_EventDetailDialog_new"></a>

### new EventDetailDialog()
Event Detail Dialog Component
Dialog Windows for Events.

<a name="LessonDay"></a>

## LessonDay ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [LessonDay](#LessonDay) ⇐ <code>Component</code>
    * [new LessonDay()](#new_LessonDay_new)
    * _instance_
        * [.startTimer()](#LessonDay+startTimer)
        * [.stopTimer()](#LessonDay+stopTimer)
    * _static_
        * [.setEvents](#LessonDay.setEvents)
        * [.refreshSchedule](#LessonDay.refreshSchedule)
        * [.getTimeSlot](#LessonDay.getTimeSlot)
        * [.handleEventClick](#LessonDay.handleEventClick)
        * [.handleCloseEventDetails](#LessonDay.handleCloseEventDetails)
        * [.getWeekKey](#LessonDay.getWeekKey)
        * [.getDayKey](#LessonDay.getDayKey)
        * [.checkForVszhawEvent](#LessonDay.checkForVszhawEvent)

<a name="new_LessonDay_new"></a>

### new LessonDay()
Lesson Day Component
Lesson information container for one day.

<a name="LessonDay+startTimer"></a>

### lessonDay.startTimer()
Function that start a timer that updates activeSlot state every 60000 milliseconds.
Local activeSlot state is set to current time slot using getTimeSlot.

**Kind**: instance method of [<code>LessonDay</code>](#LessonDay)  
<a name="LessonDay+stopTimer"></a>

### lessonDay.stopTimer()
Ends interval started using startTimer.

**Kind**: instance method of [<code>LessonDay</code>](#LessonDay)  
<a name="LessonDay.setEvents"></a>

### LessonDay.setEvents
Function called on store change.
Sets local vszhawEvents state to match store events state

**Kind**: static property of [<code>LessonDay</code>](#LessonDay)  
<a name="LessonDay.refreshSchedule"></a>

### LessonDay.refreshSchedule
Function called when store changes.
Sets local slots, displayDay and schedule states to match store.

**Kind**: static property of [<code>LessonDay</code>](#LessonDay)  
<a name="LessonDay.getTimeSlot"></a>

### LessonDay.getTimeSlot
Function that returns current time slot in a given list of time slots.

**Kind**: static property of [<code>LessonDay</code>](#LessonDay)  

| Param | Type |
| --- | --- |
| slots | [<code>Array.&lt;slot&gt;</code>](#slot) | 

<a name="LessonDay.handleEventClick"></a>

### LessonDay.handleEventClick
Function that sets local eventDetailsOpen state to true and eventForDetails to the given param, after checking if the clicked event contains actual information (not. f.ex. holiday).
Doing so will cause model to open.

**Kind**: static property of [<code>LessonDay</code>](#LessonDay)  
<a name="LessonDay.handleCloseEventDetails"></a>

### LessonDay.handleCloseEventDetails
Function that sets local eventDetailsOpen state to false and eventForDetails to null.
Doing so will cause model to close.

**Kind**: static property of [<code>LessonDay</code>](#LessonDay)  
<a name="LessonDay.getWeekKey"></a>

### LessonDay.getWeekKey
Function will return the first day of the week for the given date formatted as YYYY-MM-DD

**Kind**: static property of [<code>LessonDay</code>](#LessonDay)  

| Param | Type |
| --- | --- |
| displayDay | <code>Date</code> | 

<a name="LessonDay.getDayKey"></a>

### LessonDay.getDayKey
Function will return the given date formatted as YYYY-MM-DD

**Kind**: static property of [<code>LessonDay</code>](#LessonDay)  

| Param | Type |
| --- | --- |
| displayDay | <code>Date</code> | 

<a name="LessonDay.checkForVszhawEvent"></a>

### LessonDay.checkForVszhawEvent
Function returns the next vszhawEvents, if one exists during current week.

**Kind**: static property of [<code>LessonDay</code>](#LessonDay)

<a name="LessonWeek"></a>

## LessonWeek ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [LessonWeek](#LessonWeek) ⇐ <code>Component</code>
    * [new LessonWeek()](#new_LessonWeek_new)
    * _instance_
        * [.startTimer()](#LessonWeek+startTimer)
        * [.stopTimer()](#LessonWeek+stopTimer)
    * _static_
        * [.setEvents](#LessonWeek.setEvents)
        * [.refreshSchedule](#LessonWeek.refreshSchedule)
        * [.getTimeSlot](#LessonWeek.getTimeSlot)
        * [.handleEventClick](#LessonWeek.handleEventClick)
        * [.handleCloseEventDetails](#LessonWeek.handleCloseEventDetails)
        * [.getWeekKey](#LessonWeek.getWeekKey)
        * [.checkForVszhawEvent](#LessonWeek.checkForVszhawEvent)

<a name="new_LessonWeek_new"></a>

### new LessonWeek()
Lesson Week Component
Used to display Week Schedule.

<a name="LessonWeek+startTimer"></a>

### lessonWeek.startTimer()
Function that start a timer that updates activeSlot state every 60000 milliseconds.
Local activeSlot state is set to current time slot using getTimeSlot.

**Kind**: instance method of [<code>LessonWeek</code>](#LessonWeek)  
<a name="LessonWeek+stopTimer"></a>

### lessonWeek.stopTimer()
Ends interval started using startTimer.

**Kind**: instance method of [<code>LessonWeek</code>](#LessonWeek)  
<a name="LessonWeek.setEvents"></a>

### LessonWeek.setEvents
Function called on store change.
Sets local vszhawEvents state to match store events state

**Kind**: static property of [<code>LessonWeek</code>](#LessonWeek)  
<a name="LessonWeek.refreshSchedule"></a>

### LessonWeek.refreshSchedule
Function called when store changes.
Sets local slots, displayDay and schedule states to match store.

**Kind**: static property of [<code>LessonWeek</code>](#LessonWeek)  
<a name="LessonWeek.getTimeSlot"></a>

### LessonWeek.getTimeSlot
Function that returns current time slot in a given list of time slots.

**Kind**: static property of [<code>LessonWeek</code>](#LessonWeek)  

| Param | Type |
| --- | --- |
| slots | [<code>Array.&lt;slot&gt;</code>](#slot) | 

<a name="LessonWeek.handleEventClick"></a>

### LessonWeek.handleEventClick
Function that sets local eventDetailsOpen state to true and eventForDetails to the given param, after checking if the clicked event contains actual information (not. f.ex. holiday).
Doing so will cause model to open.

**Kind**: static property of [<code>LessonWeek</code>](#LessonWeek)  
<a name="LessonWeek.handleCloseEventDetails"></a>

### LessonWeek.handleCloseEventDetails
Function that sets local eventDetailsOpen state to false and eventForDetails to null.
Doing so will cause model to close.

**Kind**: static property of [<code>LessonWeek</code>](#LessonWeek)  
<a name="LessonWeek.getWeekKey"></a>

### LessonWeek.getWeekKey
Function will return the first day of the week for the given date.

**Kind**: static property of [<code>LessonWeek</code>](#LessonWeek)  

| Param | Type |
| --- | --- |
| displayDay | <code>Date</code> | 

<a name="LessonWeek.checkForVszhawEvent"></a>

### LessonWeek.checkForVszhawEvent
Function returns the next vszhawEvents, if one exists during current week.

**Kind**: static property of [<code>LessonWeek</code>](#LessonWeek) 

<a name="NavigationWeek"></a>

## NavigationWeek ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [NavigationWeek](#NavigationWeek) ⇐ <code>Component</code>
    * [new NavigationWeek()](#new_NavigationWeek_new)
    * [.refreshNavigation](#NavigationWeek.refreshNavigation)
    * [.handleDateClick](#NavigationWeek.handleDateClick)
    * [.handleWeekBackClick](#NavigationWeek.handleWeekBackClick)
    * [.handleWeekForwardClick](#NavigationWeek.handleWeekForwardClick)

<a name="new_NavigationWeek_new"></a>

### new NavigationWeek()
Navigation Week Component
Week days Mon-Sat used for navigation.

<a name="NavigationWeek.refreshNavigation"></a>

### NavigationWeek.refreshNavigation
Function called when store changes.
Sets local displayDay and displayWeek state to match store.

**Kind**: static property of [<code>NavigationWeek</code>](#NavigationWeek)  
<a name="NavigationWeek.handleDateClick"></a>

### NavigationWeek.handleDateClick
Function set current date to given date using gotoDay action

**Kind**: static property of [<code>NavigationWeek</code>](#NavigationWeek)  

| Param | Type |
| --- | --- |
| newDate | <code>date</code> | 

<a name="NavigationWeek.handleWeekBackClick"></a>

### NavigationWeek.handleWeekBackClick
Function that  changes day by calling gotoDay action.
Before calling gotoDay it subtracts a week from the current date.

**Kind**: static property of [<code>NavigationWeek</code>](#NavigationWeek)  
<a name="NavigationWeek.handleWeekForwardClick"></a>

### NavigationWeek.handleWeekForwardClick
Function that  changes day by calling gotoDay action.
Before calling gotoDay it adds a week from the current date.

**Kind**: static property of [<code>NavigationWeek</code>](#NavigationWeek)  

<a name="ScheduleContextMenu"></a>

## ScheduleContextMenu ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [ScheduleContextMenu](#ScheduleContextMenu) ⇐ <code>Component</code>
    * [new ScheduleContextMenu()](#new_ScheduleContextMenu_new)
    * [.refreshState](#ScheduleContextMenu.refreshState)
    * [.handleGoToTodayClick](#ScheduleContextMenu.handleGoToTodayClick)
    * [.handleOpen](#ScheduleContextMenu.handleOpen)
    * [.handleClose](#ScheduleContextMenu.handleClose)
    * [.handleClearSearch](#ScheduleContextMenu.handleClearSearch)
    * [.refreshPossibleNames](#ScheduleContextMenu.refreshPossibleNames)
    * [.handleSuggestionsFetchRequested](#ScheduleContextMenu.handleSuggestionsFetchRequested)
    * [.handleSuggestionsClearRequested](#ScheduleContextMenu.handleSuggestionsClearRequested)
    * [.handleChange](#ScheduleContextMenu.handleChange)
    * [.handleKeyDown](#ScheduleContextMenu.handleKeyDown)
    * [.handleSearch](#ScheduleContextMenu.handleSearch)
    * [.getSuggestions](#ScheduleContextMenu.getSuggestions)
    * [.getSuggestionValue](#ScheduleContextMenu.getSuggestionValue)
    * [.onSuggestionSelected](#ScheduleContextMenu.onSuggestionSelected)

<a name="new_ScheduleContextMenu_new"></a>

### new ScheduleContextMenu()
Schedule Context Menu Component

<a name="ScheduleContextMenu.refreshState"></a>

### ScheduleContextMenu.refreshState
Function called on store change.
Set local currentSearch state to match store.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  
<a name="ScheduleContextMenu.handleGoToTodayClick"></a>

### ScheduleContextMenu.handleGoToTodayClick
Function that prevents the default behavior of an element and uses the gotoDay action to go to current day.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  
<a name="ScheduleContextMenu.handleOpen"></a>

### ScheduleContextMenu.handleOpen
Function used to open Schedule Search by setting isScheduleSearchOpen state to true.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  
<a name="ScheduleContextMenu.handleClose"></a>

### ScheduleContextMenu.handleClose
Function used to close Schedule Search by setting isScheduleSearchOpen state to false.
Resets value state.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  
<a name="ScheduleContextMenu.handleClearSearch"></a>

### ScheduleContextMenu.handleClearSearch
Function clears search by calling clearSearch action

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  
<a name="ScheduleContextMenu.refreshPossibleNames"></a>

### ScheduleContextMenu.refreshPossibleNames
Function called on store change.
Sets local possibleNames to match store.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  
<a name="ScheduleContextMenu.handleSuggestionsFetchRequested"></a>

### ScheduleContextMenu.handleSuggestionsFetchRequested
Function used to set local suggestions state by calling getSuggestions.
Used by Autosuggest.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  

| Param | Type |
| --- | --- |
| value | <code>string</code> | 

<a name="ScheduleContextMenu.handleSuggestionsClearRequested"></a>

### ScheduleContextMenu.handleSuggestionsClearRequested
Function used to clear local suggestions state.
Used by Autosuggest.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  
<a name="ScheduleContextMenu.handleChange"></a>

### ScheduleContextMenu.handleChange
Function used to set local value state.
Used by Autosuggest.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  
<a name="ScheduleContextMenu.handleKeyDown"></a>

### ScheduleContextMenu.handleKeyDown
Function called on every key press and prevents the default.
Selects suggestion on enter press using handleSearch.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  
<a name="ScheduleContextMenu.handleSearch"></a>

### ScheduleContextMenu.handleSearch
Function that get schedule for search by calling getSchedule action and closes modular using handleClose.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  
<a name="ScheduleContextMenu.getSuggestions"></a>

### ScheduleContextMenu.getSuggestions
Function that filters possibleNames by value.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  

| Param | Type |
| --- | --- |
| value | <code>string</code> | 

<a name="ScheduleContextMenu.getSuggestionValue"></a>

### ScheduleContextMenu.getSuggestionValue
Function that get suggestion value from given suggestion

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  
<a name="ScheduleContextMenu.onSuggestionSelected"></a>

### ScheduleContextMenu.onSuggestionSelected
Function that selects suggestion using handleSearch.
Prevents Default.

**Kind**: static property of [<code>ScheduleContextMenu</code>](#ScheduleContextMenu)  

<a name="VszhawEvent"></a>

## VszhawEvent ⇐ <code>Component</code>
**Kind**: global class  
**Extends**: <code>Component</code>  

* [VszhawEvent](#VszhawEvent) ⇐ <code>Component</code>
    * [new VszhawEvent()](#new_VszhawEvent_new)
    * [.gotoLink](#VszhawEvent.gotoLink)

<a name="new_VszhawEvent_new"></a>

### new VszhawEvent()
Vszhaw Event Component
Container for Event, to place event in schedule

<a name="VszhawEvent.gotoLink"></a>

### VszhawEvent.gotoLink
Function that forwards to given link

**Kind**: static property of [<code>VszhawEvent</code>](#VszhawEvent)  

| Param | Type |
| --- | --- |
| link | <code>string</code> | 


