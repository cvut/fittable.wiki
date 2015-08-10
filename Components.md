Components hierarchy and props interactions.

_Note: This document is primarily for refactoring purposes, see #44. It will likely be outdated in a few weeks._

## Shared props

### Internal Callbacks

This tracks some callback properties and how they are passed into deeper components. If component just passes the callback to its children, it is marked with `→`. Of course, the deeper this rabbit hole goes, the bigger the need for refactoring.

This should help us indentify what actions should be exposed for one-way dataflow.

* onWeekChange: Fittable.handleChangeViewDate
  - Controls _changes behaviour based on viewport size_
    + WeekNav(onPrevClick, onNextClick)
* onDateChange: Fittable.handleChangeViewDate 
  - Controls _why is this prop duplicated?_
  - Timetable → Day → EventBox → EventDetail
* onSettingsPanelChange: Fittable.handleChangeSettingsPanel
  - Controls → FunctionsBar(onPanelToggle)
* onSelDayChange: Fittable.handleChangeSelectedDay
  - Controls _changes behaviour based on viewport size_
    + WeekNav(onPrevClick, onNextClick)
* onFilterChange: Fittable.handleChangeFilter
  - FunctionsSidebar → FunctionFilter
* onSettingChange: Fittable.handleChangeSetting
  - FunctionsSidebar → FunctionSettings
* onRefreshNeed: Fittable.handleRefreshNeed
  - FunctionsSidebar → FunctionSettings(onLanguageChange)
* onViewChange: Fittable.handleChangeView
  - FunctionsSidebar → FunctionSearch
  - Timetable → Day → EventBox → EventDetail
* onSearch: Fittable.search
  - FunctionsSidebar → FunctionSearch
* onDetailShow: Timetable.showDetailOn
  - Day → EventBox(onClick) → EventDetail(showDetailOn)

## Components

* [Fittable](#fittable)
  - [Controls](#controls)
    + [ViewDate](#viewdate)
    + [WeekNav](#weeknav)
    + [FunctionsBar](#functionsbar)
    + [WeekSwitcher](#weekswitcher) extends Toggleable
  - [Timetable](#timetable)
    + [Day](#day)
      * [EventBox](#eventbox)
        - [EventDetail](#eventdetail)
    + [NowIndicator](#nowindicator)
  - [FunctionsSidebar](#functionssidebar)
    + [FunctionSettings](#functionsettings)
    + [FunctionSearch](#functionsearch)
    + [FunctionFilter](#functionfilter)
  - [Spinner](#spinner)
  - [Error](#error)

### Fittable

Props:

* locale
* layout
* colors
* days7
* facultygrid

State:

```js
{
  viewDate: new Moment().startOf('isoweek'),
  prevViewDate: new Moment().startOf('isoweek'),
  layout: 'horizontal',
  selectedDay: new Moment().isoWeekday() - 1,
  displayFilter: {
    'laboratory': true,
    'tutorial': true,
    'lecture': true,
    'exam': true,
    'assessment': true,
    'course_event': true,
    'other': true,
  },
  // FIXME: this should be loaded dynamically from Sirius!
  grid: {
    starts: 7.5,
    ends: 21.5,
    lessonDuration: 0.875,
  },
  functionOpened: null,
  waiting: true,
  options: this.props,
  searchResults: [],
  error: false,
  errorType: null,
  mutedError: false,
}
```

Children:

* [Controls](#controls)
  * viewDate
  * _onWeekChange_
  * _onDateChange_
  * semester
  * _onSettingsPanelChange_
  * days7
  * _onSelDayChange_
  * selectedDay
* [Timetable](#timetable)
  - grid
  - viewDate
  - layout
  - weekEvents
  - displayFilter
  - functionsOpened
  - selectedDay
  - _onViewChange_
  - linkNames
  - colored
  - days7
  - onDateChange
* [FunctionsSidebar](#functionssidebar)
  * opened
  * displayFilter
  * _onSettingChange_
  * _onRefreshNeed_
  * options
  * _onViewChange_
  * _onSearch_
  * searchResults
* [Spinner](#spinner)
  - show
* [Error](#error)
  * muted
  * shown
  * type

### Controls

Props:

```js
onWeekChange: PropTypes.func.isRequired,
onSelDayChange: PropTypes.func.isRequired,
onSettingsPanelChange: PropTypes.func.isRequired,
viewDate: momentPropType,
days7: PropTypes.bool,
selectedDay: PropTypes.number,
semester: PropTypes.string,
```

Children:

* [ViewDate](#viewdate)
  - viewDate
  - selectedDay
  - days7
* [WeekNav](#weeknav)
  - _onCalClick_
  - _onPrevClick_
  - _onNextClick_
  - viewDate
  - selectedDay
* [FunctionsBar](#functionsbar)
  - _onPanelToggle_
* [WeekSwitcher](#weekswitcher)
  - viewDate
  - _onDateChange_
  - semester

### ViewDate

Props:

```js
viewDate: momentPropType,
selectedDay: PropTypes.number,
days7: PropTypes.bool,
```

State:

```js
open: false
```


### WeekNav

Props:

```js
onCalClick: PropTypes.func,
onPrevClick: PropTypes.func,
onNextClick: PropTypes.func,
viewDate: momentPropType,
selectedDay: PropTypes.number,
```

### FunctionsBar

Props:

```js
onPanelToggle: PropTypes.func,
```

### WeekSwitcher

**extends Toggleable**

Props:

```js
viewDate: momentPropType,
onDateChange: PropTypes.func,
semester: PropTypes.string,
```

### Timetable

Props:

```js
grid: gridPropType,
viewDate: momentPropType,
layout: PropTypes.string,
weekEvents: PropTypes.array, // todo: use events array shape instead
displayFilter: PropTypes.object,
functionsOpened: PropTypes.string,
selectedDay: PropTypes.number,
onViewChange: PropTypes.func,
linkNames: PropTypes.object,
colored: PropTypes.bool,
days7: PropTypes.bool,
onDateChange: PropTypes.func,
```

State:

```js
detailShownOn: -1,
popupsOpened: 0,
```

Children:

* [Day](#day)
  - id
  - key
  - dayNum
  - events
  - _onDetailShow_
  - displayFilter
  - onViewChange
  - linkNames
  - active
  - selected
  - colored
  - _onDateChange_
* [NowIndicator](#nowindicator)
  - timelineStartHour
  - timelineStartMins
  - timelineLength
  - viewDate
  - closestEvent

### NowIndicator

Props:

```js
timelineStartHour: PropTypes.number,
timelineStartMins: PropTypes.number,
timelineLength: PropTypes.number,
viewDate: momentPropType,
closestEvent: eventPropType,
```

### Day

Props:

```js
id: PropTypes.number.isRequired,
dayNum: PropTypes.number.isRequired,
events: PropTypes.array, // FIXME: validate events' shape
showDetailOn: PropTypes.number,
colored: PropTypes.bool,
linkNames: PropTypes.object, // FIXME: validate shape
onDetailShow: PropTypes.func,
onViewChange: PropTypes.func,
onDateChange: PropTypes.func,
active: PropTypes.bool,
selected: PropTypes.bool,
```

Children:

* [EventBox](#eventbox)
  - key
  - data
  - detailShown
  - _onClick_
  - openFromBottom
  - colored
  - _onViewChange_
  - _onDateChange_
  - linkNames

### EventBox

Props:

```js
onViewChange: PropTypes.func.isRequired,
onClick: PropTypes.func.isRequired,
onDateChange: PropTypes.func.isRequired,
linkNames: PropTypes.object,
colored: PropTypes.bool,
data: PropTypes.shape({
  id: PropTypes.number,
  course: PropTypes.string,
  appear: PropTypes.string,
  type: PropTypes.string,
}),
```

Children:

* [EventDetail](#eventdetail)
  - data
  - _onViewChange_
  - _onDateChange_
  - _showDetailOn_
  - linkNames

### EventDetail

Props:

```js
onViewChange: PropTypes.func,
showDetailOn: PropTypes.func,
onDateChange: PropTypes.func,
linkNames: PropTypes.object,
data: PropTypes.object,
```

### FunctionsSidebar

Props:

```js
opened: PropTypes.oneOf(['settings', 'search', 'filter']),
onSettingsChange: PropTypes.func,
onRefreshNeed: PropTypes.func,
options: PropTypes.shape(optionsType),
onSearch: PropTypes.func,
searchResults: PropTypes.array, // FIXME: shared type
onViewChange: PropTypes.func,
displayFilter: PropTypes.objectOf(PropTypes.bool), // FIXME: shared type
onFilterChange: PropTypes.func,
```

Children:

* [FunctionSettings](#functionsettings)
  - _onSettingsChange_
  - _onLanguageChange_
  - options
* [FunctionSearch](#functionsearch)
  - _onSearch_
  - searchResults
  - _onViewChange_
* [FunctionFilter](#functionfilter)
  - displayFilter
  - _onFilterChange_

### FunctionSettings

Props:

```js
onSettingChange: PropTypes.func,
onLanguageChange: PropTypes.func,
options: PropTypes.shape({
  layout: PropTypes.oneOf(['horizontal', 'vertical']),
  colors: PropTypes.bool,
  days7: PropTypes.bool,
  facultygrid: PropTypes.bool,
}),
```

### FunctionSearch

Props:

```js
onSearch: PropTypes.func,
onViewChange: PropTypes.func,
searchResults: PropTypes.arrayOf(PropTypes.shape({
  id: PropTypes.number,
  type: PropTypes.string,
  title: PropTypes.string,
})),
```

### FunctionFilter

Props:

```js
displayFilter: PropTypes.objectOf(PropTypes.bool),
onFilterChange: PropTypes.func,
```

### Error

Props:

```js
type: PropTypes.oneOfType([PropTypes.string, PropTypes.object]),
shown: PropTypes.bool,
muted: PropTypes.bool,
```

### Spinner

Props:

```js
show: PropTypes.bool,
```
