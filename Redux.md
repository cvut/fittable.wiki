Based on [[Components]] and callbacks interactions.

Goals:

* Extract state from components outside to a single store ([handled by Redux](https://gaearon.github.io/redux/docs/basics/Store.html))
* Eliminate state-changing callbacks with one-way flow actions dispatched from callbacks.
* Expose extension points through actions and [middleware](https://gaearon.github.io/redux/docs/advanced/Middleware.html).

Initially the original callbacks hierarchy can be maintained; the implementation of the original callback (e.g. `onWeekChange`) will be replaced by action dispatch passed to reducer.

As a next step, internal state of components (i.e. member variables which are not even `state` member) will be replaced either by props or state.

Finally, some deeper components could be turned to [“smart components”](https://gaearon.github.io/redux/docs/basics/UsageWithReact.html) which can talk to store / dispatch actions. While it is recommended to keep these components to a minimum (i.e. only a root component), it doesn't make much sense for highly specialised components in our codebase which assume a lot of things about their context. Alternatively we can skip this step and start to massively break down our components.

## State

### Current status

The following data are somehow held within application state (based on Fittable component:

User preferences:

* locale (_NOTE: this is internally held by Counterpoint library_)
* layout
* colors
* days7 (7-day calendar)
* facultygrid (i.e. display timetable number instead of time)

Displayed dates:

* viewDate (current week which is displayed)
* prevViewDate (for determining if we moved the view forward or backwards)
* selectedDay (day to be displayed in mobile view)

Events data:

* weekEvents (array of events from actually displayed week)
* exceptions
* grid

Function sidebars

* functionOpened
* searchResults
* displayFilter

Misc

* waiting
* linkNames (array of translations id -> fullname for objects like teachers or courses)
* error
* errorType
* mutedError

### Goals

* One canonical source of truth for derived data
  - i.e. viewDate can be calculated from selectedDay (more better we should introduce dateRange variable, keep in mind the month view)
  - events data should not be handled outside of components
  - use [reselect](https://github.com/faassen/reselect) for memoization and other nice properties
* Avoid static properties in state
  - What can be passed as prop in component's initialization should be handled as such; e.g. dependency injection
* Separate state by domain
  - I.e. settings and events data could live in separate subtrees
  - This will be especially useful for extension points, e.g. implementing sidebars as injected components

## Actions

Top-level actions:

* I want to look at different week
* I want to look at different day (if I'm on mobile)
* I want to switch my locale, layout, view weekends or timetable hours
* I want to see details about some event
* I want to see somebody else's timetable or perhaps a timetable for a room

* I want to see only some events, like lectures
* I want to search for stuff

Internal actions:

* Get faculty data for faculty grid
* Get semester data, e.g. number of current week, when the semester ends etc.
