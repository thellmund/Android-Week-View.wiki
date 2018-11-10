The following listeners can be set on `WeekView`. 

## Event click listeners

### EventClickListener
- Set via `setOnEventClickListener(EventClickListener<T> listener)`
- Get via `EventClickListener getEventClickListener()`
- Methods:
  - `onEventClick(T data, RectF eventRect)`: Returns the `WeekViewDisplayable` which the user has tapped and the `RectF` that marks its current position on the screen.

### EventLongPressListener
- Set via `setEventLongPressListener(EventLongPressListener<T> listener)`
- Get via `EventLongPressListener getEventLongPressListener()`
- Methods:
  - `onEventLongPress(T data, RectF eventRect)`: Returns the `WeekViewDisplayable` which the user has long-pressed and the `RectF` that marks its current position on the screen.

### EmptyViewClickListener
- Set via `setEmptyViewClickListener(EmptyViewClickListener listener)`
- Get via `EmptyViewClickListener getEmptyViewClickListener()`
- Methods:
  - `onEmptyViewClicked(Calendar time)`: Returns the `Calendar` time associated with the position at which the user has tapped the screen.

### EmptyViewLongPressListener
- Set via `setEmptyViewLongPressListener(EmptyViewLongPressListener listener)`
- Get via `EmptyViewLongPressListener getEmptyViewLongPressListener()`
- Methods:
  - `onEmptyViewLongPress(Calendar time)`: Returns the `Calendar` time associated with the position at which the user has long-pressed the screen.

## Data loading callbacks

### MonthLoader.MonthChangeListener
- Set via `setMonthChangeListener(MonthLoader.MonthChangeListener<T> listener)`
- Get via `MonthLoader.MonthChangeListener getMonthChangeListener()`
- Methods:
  - `List<WeekViewDisplayable<T>> onMonthChange(Calendar startDate, Calendar endDate)`: Provides the `startDate` and `endDate` of the month for which events are to be loaded. Expects a list of `WeekViewDisplayable<T>` as the result.

### WeekViewLoader
- Set via `setWeekViewLoader(WeekViewLoader<T> weekViewLoader)`
- Get via `WeekViewLoader<T> getWeekViewLoader()`
- Methods:
  - `double toWeekViewPeriodIndex(Calendar date)`: Converts a date into a period index that indicates when you want to load new data. Dates that are later in time should have a greater return value.
  - `List<WeekViewDisplayable<T>> onLoad(int periodIndex)`: Loads events for the provided `periodIndex`. Expects a list of `WeekViewDisplayable<T>` as the result.

## Scrolling

### ScrollListener
- Set via `setScrollListener(ScrollListener scrollListener)`
- Get via `ScrollListener getScrollListener()`
- Methods:
  - `onFirstVisibleDayChanged(Calendar newFirstVisibleDay, Calendar oldFirstVisibleDay)`: Called when the first visible day in `WeekView` has changed. Provides both the old and the new first visible day.

## Date formatting

### DateTimeInterpreter
- Set via `setDateTimeInterpreter(DateTimeInterpreter dateTimeInterpreter)`
- Get via `DateTimeInterpreter getDateTimeInterpreter()`
- Methods:
  - `String interpretShortDate(Calendar date)`: Provides the current date and expects a `String` of the formatted short date. This method is called if `WeekView` displays 7 or more days.
  - `String interpretDate(Calendar date)`: Provides the current date and expects a `String` of the formatted date.
  - `String interpretTime(int hour)`: Provides the current hour and expects a `String` of the formatted current hour.