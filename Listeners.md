The following listeners can be set on `WeekView`. 

---

## Event click listeners

### OnEventClickListener
`onEventClick(data: T, eventRect: RectF)`: Returns the data `T` of the `WeekViewDisplayable<T>` which the user has tapped and the `RectF` that marks its current position on the screen.
  
### EventClickListener
Deprecated. Use `OnEventClickListener`.

### OnEventLongClickListener
`onEventLongPress(data: T, eventRect: RectF)`: Returns the `WeekViewDisplayable` which the user has long-pressed and the `RectF` that marks its current position on the screen.

### EventLongPressListener
Deprecated. Use `OnEventLongClickListener`.

### OnEmptyViewClickListener
`onEmptyViewClicked(time: Calendar)`: Returns the `Calendar` time associated with the position at which the user has tapped the screen.

### EmptyViewClickListener
Deprecated. Use `OnEmptyViewClickListener`.

### OnEmptyViewLongClickListener
`onEmptyViewLongPress(time: Calendar)`: Returns the `Calendar` time associated with the position at which the user has long-pressed the screen.

### EmptyViewLongPressListener
Deprecated. Use `OnEmptyViewLongClickListener`.

---

## Data loading callbacks

### OnLoadMoreListener
`onLoadMore(startDate: Calendar, endDate: Calendar)`: Provides the `startDate` and `endDate` of the month for which events are to be loaded. 

### OnMonthChangeListener
`onMonthChange(startDate: Calendar, endDate: Calendar): List<WeekViewDisplayable<T>>`: Provides the `startDate` and `endDate` of the month for which events are to be loaded. Expects a list of `WeekViewDisplayable<T>` as the result.

### MonthChangeListener
Deprecated. Use `OnMonthChangeListener`.

### WeekViewLoader
Deprecated. Use `MonthLoader` or submit events directly via `WeekView.submit(List<WeekViewDisplayable<>>)`.

---

## Scrolling

### ScrollListener
`onFirstVisibleDateChanged(date: Calendar)`: Called when the first visible date in `WeekView` has changed. 

### OnRangeChangedListener
`onRangeChanged(firstVisibleDate: Calendar, lastVisibleDate: Calendar)`: Called when the range of visible dates in `WeekView` has changed.

---

## Date formatting

### DateTimeInterpreter
`interpretDate(date: Calendar): String`: Provides the current date and expects a `String` of the formatted date.<br>
`interpretTime(hour: Int): String`: Provides the current hour and expects a `String` of the formatted current hour.<br>
`onSetNumberOfDays(days: Int)`: Called when the number of displayed days has changed. Can be used to change the format used for formatting dates.