Components hierarchy and props interactions.

_Note: This document is primarily for refactoring purposes, see #44. It will likely be outdated in a few weeks._

### Shared properties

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
{
  onWeekChange: PropTypes.func.isRequired,
  onSelDayChange: PropTypes.func.isRequired,
  onSettingsPanelChange: PropTypes.func.isRequired,
  viewDate: momentPropType,
  days7: PropTypes.bool,
  selectedDay: PropTypes.number,
  semester: PropTypes.string,
}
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
