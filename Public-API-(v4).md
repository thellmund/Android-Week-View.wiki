## `Core` module

### Properties

#### `firstDayOfWeek: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the first day of the week. Possible values are `java.util.Calendar.SUNDAY`, `java.util.Calendar.MONDAY`, `java.util.Calendar.TUESDAY`, `java.util.Calendar.WEDNESDAY`, `java.util.Calendar.THURSDAY`, `java.util.Calendar.FRIDAY`, `java.util.Calendar.SATURDAY`.

#### `firstVisibleDate: Calendar?`
Returns the first visible date in `WeekView`.

#### `firstVisibleHour: Double`
Returns the first hour that is visible on the screen.

#### `lastVisibleDate: Calendar?`
Returns the last visible date in `WeekView`.

#### `typeface: Typeface`
###### ℹ️ This attribute can also be set in XML.
Returns the typeface used for events, time labels and date labels.

#### `numberOfVisibleDays: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the number of days currently displayed in `WeekView`.

#### `isShowFirstDayOfWeekFirst: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether the first day of the week should be displayed at the start position when `WeekView` is rendered for the first time.

#### `isShowHeaderRowBottomLine: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether a horizontal line should be displayed at the bottom of the header row.

#### `headerRowBottomLineColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the color of the horizontal line at the bottom of the header row.

#### `headerRowBottomLineWidth: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the stroke width of the horizontal line at the bottom of the header row.

#### `showHeaderRowBottomShadow: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether a shadow should be displayed at the bottom of the header row.

#### `headerRowBottomShadowColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the color of the shadow at the bottom of the header row.

#### `headerRowBottomShadowRadius: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the radius of the shadow at the bottom of the header row.

#### `showWeekNumber: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether the current week number is displayed in the header.

#### `weekNumberTextColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the text color of the week number.

#### `weekNumberTextSize: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the text size of the week number.

#### `weekNumberBackgroundColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the color of the week number's background.

#### `weekNumberBackgroundCornerRadius: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the corner radius of the week number's background.

#### `timeColumnPadding: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the padding in the time column to the left and right side of the time label.

#### `timeColumnTextColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the text color of the labels in the time column.

#### `timeColumnBackgroundColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the background color of the time column.

#### `timeColumnTextSize: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the text size of the labels in the time column.

#### `isShowMidnightHour: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether the label for the midnight hour is displayed in the time column. This setting is only considered if `isShowTimeColumnHourSeparator` is set to `true`.

#### `isShowTimeColumnHourSeparators: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether a horizontal line is displayed for each hour in the time column.

#### `timeColumnHoursInterval: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the interval in which time labels are displayed in the time column.

#### `isShowTimeColumnSeparator: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether a vertical line is displayed between the time column and the calendar grid.

#### `timeColumnSeparatorColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the color of the time column separator.

#### `timeColumnSeparatorWidth: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the stroke width of the time column separator.

#### `headerRowPadding: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the vertical header row padding.

#### `headerRowBackgroundColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the header row background color.

#### `headerRowTextColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the text color used for all date labels except today.

#### `todayHeaderTextColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the text color used for today's date label.

#### `headerRowTextSize: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the text size of all date labels.

#### `eventCornerRadius: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the corner radius of an event chip.

#### `eventTextSize: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the text size of a single event chip.

#### `isAdaptiveEventTextSize: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether the text size of the event chip is adapting to the chip’s height.

#### `allDayEventTextSize: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the text size of an all-day event chip.

#### `defaultEventTextColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the default text color of an event chip.

#### `eventPaddingHorizontal: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the horizontal padding within an event chip.

#### `eventPaddingVertical: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the vertical padding within an event chip.

#### `defaultEventColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the default background color of an event chip.

#### `columnGap: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the column gap at the end of each day.

#### `overlappingEventGap: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the horizontal gap between overlapping event chips.

#### `eventMarginVertical: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the vertical margin between the event chips of consecutive events.

#### `eventMarginHorizontal: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the horizontal padding used in single-day view.

#### `dayBackgroundColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the background color of a day.

#### `todayBackgroundColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the background color of the current date.

#### `isShowDistinctWeekendColor: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether weekends should have a background color different from `dayBackgroundColor`. The weekend background colors can be defined by `pastWeekendBackgroundColor` and `futureWeekendBackgroundColor`.

#### `isShowDistinctPastFutureColor: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether past and future days should have background colors different from `dayBackgroundColor`. The past and future day colors can be defined by `pastBackgroundColor` and `futureBackgroundColor`.

#### `pastBackgroundColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the background color for past dates. If not explicitly set, `WeekView` will use `dayBackgroundColor`.

#### `pastWeekendBackgroundColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the background color for past weekend dates. If not explicitly set, `WeekView` will use `pastBackgroundColor`.

#### `futureBackgroundColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the background color for future dates. If not explicitly set, `WeekView` will use `dayBackgroundColor`.

#### `futureWeekendBackgroundColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the background color for future weekend dates. If not explicitly set, `WeekView` will use `futureBackgroundColor`.

#### `hourHeight: Float`
###### ℹ️ This attribute can also be set in XML.
Returns the current height of an hour.

#### `minHourHeight: Float`
###### ℹ️ This attribute can also be set in XML.
Returns the minimum height of an hour. This limits how far a user can zoom out.

#### `maxHourHeight: Float`
###### ℹ️ This attribute can also be set in XML.
Returns the maximum height of an hour. This limits how far a user can zoom in.

#### `isShowCompleteDay: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether the complete day should be shown. If `true`, `hourHeight` automatically adjusts to make sure all hours between `minHour` and `maxHour` are displayed.

#### `isShowNowLine: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether a horizontal line should be displayed at the current time.

#### `nowLineColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the color of the horizontal now line.

#### `nowLineStrokeWidth: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the stroke width of the horizontal now line.

#### `isShowNowLineDot: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether a dot at the start of the now line is displayed. The dot is only displayed if `showNowLine` is set to `true`.

#### `nowLineDotColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the color of the dot at the start of the now line.

#### `nowLineDotRadius: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the radius of the dot at the start of the now line.

#### `isShowHourSeparators: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether horizontal lines are displayed as separators between hours.

#### `hourSeparatorColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the stroke color of the hour separators.

#### `hourSeparatorStrokeWidth: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the stroke width of the hour separators.

#### `isShowDaySeparators: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether vertical lines are displayed as separators between dates.

#### `daySeparatorColor: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the color of the separators between dates.

#### `daySeparatorStrokeWidth: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the stroke width of the separators between dates.

#### `minDate: Calendar?`
###### ℹ️ This attribute can also be set in XML.
Returns the minimum date that `WeekView` will display, or `null` if none is set. Dates before this date will not be shown.

#### `maxDate: Calendar?`
###### ℹ️ This attribute can also be set in XML.
Returns the maximum date that `WeekView` will display, or `null` if none is set. Dates after this date will not be shown.

#### `minHour: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the minimum hour that `WeekView` will display. Hours before this time will not be shown.

#### `maxHour: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the maximum hour that `WeekView` will display. Hours after this time will not be shown.

#### `xScrollingSpeed: Float`
###### ℹ️ This attribute can also be set in XML.
Returns the scrolling speed factor in horizontal direction.

#### `isHorizontalFlingEnabled: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether `WeekView` can fling horizontally.

#### `isVerticalFlingEnabled: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether `WeekView` can fling vertically.

#### `scrollDuration: Int`
###### ℹ️ This attribute can also be set in XML.
Returns the duration in milliseconds that `WeekView` uses when scrolling to a specified date.

#### `isHorizontalScrollingEnabled: Boolean`
###### ℹ️ This attribute can also be set in XML.
Returns whether `WeekView` can scroll horizontally. If `false`, `WeekView` can still scroll vertically.

#### `onEventClickListener: OnEventClickListener<T>?`
Returns the previously set `OnEventClickListener<T>`, or `null` if none was set.

#### `onEventLongClickListener: OnEventLongClickListener<T>?`
Returns the previously set `OnEventLongClickListener<T>`, or `null` if none was set.

#### `onEmptyViewClickListener: OnEmptyViewClickListener<T>?`
Returns the previously set `OnEmptyViewClickListener<T>`, or `null` if none was set.

#### `onEventLongClickListener: OnEmptyViewLongClickListener<T>?`
Returns the previously set `OnEmptyViewLongClickListener<T>`, or `null` if none was set.

#### `onMonthChangeListener: OnMonthChangeListener<T>?`
Returns the previously set `OnMonthChangeListener<T>`, or `null` if none was set.

#### `onLoadMoreListener: OnLoadMoreListener?`
Returns the previously set `OnLoadMoreListener`, or `null` if none was set.

#### `scrollListener: ScrollListener?`
Returns the previously set `ScrollListener`, or `null` if none was set.

#### `onRangeChangeListener: OnRangeChangeListener?`
Returns the previously set `OnRangeChangeListener`, or `null` if none was set.

#### `dateTimeInterpreter: DateTimeInterpreter`
Returns the previously set `DateTimeInterpreter`, or a default interpreter if none was set.

### Methods

#### `goToToday()`
Scrolls to the current date.

#### `goToCurrentTime()`
Scrolls to the current time.

#### `goToDate(date: Calendar)`
Scrolls to the specified date.

#### `goToHour(hour: Int)`
Scrolls to the specified hour.

#### `submit(items: List<WeekViewDisplayable<T>>)`
Submits a list of `WeekViewDisplayable`s to `WeekView`. If the new events fall into the currently displayed date range, this method will alsoM redraw `WeekView`.

#### `notifyDataSetChanged()`
Notifies `WeekView` that the list of events has been updated. `WeekView` will refresh and load the new events via its associated `EventsLoader`.

### Listeners

### OnEventClickListener
- `onEventClick(data: T, eventRect: RectF)`: Returns the data `T` of the `WeekViewDisplayable<T>` which the user has tapped and the `RectF` that marks its current position on the screen.

### OnEventLongClickListener
- `onEventLongClick(data: T, eventRect: RectF)`: Returns the `WeekViewDisplayable` which the user has long-pressed and the `RectF` that marks its current position on the screen.

### OnEmptyViewClickListener
- `onEmptyViewClicked(time: Calendar)`: Returns the `Calendar` time associated with the position at which the user has tapped the screen.

### OnEmptyViewLongClickListener
- `onEmptyViewLongClick(time: Calendar)`: Returns the `Calendar` time associated with the position at which the user has long-pressed the screen.

### OnLoadMoreListener
- `onLoadMore(startDate: Calendar, endDate: Calendar)`: Provides the `startDate` and `endDate` of the month for which events are to be loaded. 

### OnMonthChangeListener
- `onMonthChange(startDate: Calendar, endDate: Calendar): List<WeekViewDisplayable<T>>`: Provides the `startDate` and `endDate` of the month for which events are to be loaded. Expects a list of `WeekViewDisplayable<T>` as the result.

### ScrollListener
- `onFirstVisibleDateChanged(date: Calendar)`: Called when the first visible date in `WeekView` has changed. 

### OnRangeChangedListener
- `onRangeChanged(firstVisibleDate: Calendar, lastVisibleDate: Calendar)`: Called when the range of visible dates in `WeekView` has changed.

### DateTimeInterpreter
- `interpretDate(date: Calendar): String`: Provides the current date and expects a `String` of the formatted date.
- `interpretTime(hour: Int): String`: Provides the current hour and expects a `String` of the formatted current hour.
- `onSetNumberOfDays(days: Int)`: Called when the number of displayed days has changed. Can be used to change the format used for formatting dates.

---

## `JodaTime`, `JSR310` and `ThreeTenABP` modules

The following properties are accessible via `weekView.adapter`:

### Properties

#### `minDate: LocalDate?`
Returns the minimum date that `WeekView` will display as a `LocalDate`, or `null` if none is set. Dates before this date will not be shown.

#### `maxDate: LocalDate?`
Returns the maximum date that `WeekView` will display as a `LocalDate`, or `null` if none is set. Dates after this date will not be shown.

#### `firstVisibleDate: LocalDate?`
Returns the first visible date as a `LocalDate`

#### `lastVisibleDate: LocalDate?`
Returns the last visible date as a `LocalDate`.

### Methods

#### `goToDate(date: LocalDate)`
Shows a specific date. If it is before `minDate` or after `maxDate`, these will be shown instead.
