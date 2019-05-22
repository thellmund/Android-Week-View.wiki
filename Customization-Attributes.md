Many aspects of `WeekView` and the individual event chips can be customized – both in XML as well as in code.

## XML attributes

### Calendar configuration ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `firstDayOfWeek`: The first day of the week. Default is Monday. All possible values can be found [here](https://docs.oracle.com/javase/7/docs/api/java/util/Calendar.html#DAY_OF_WEEK). 
- `numberOfVisibleDays`: The number of days that are visible. Default is 3.
- `restoreNumberOfVisibleDays`: Defines whether `WeekView` should restore the number of visible days on configuration changes. This is useful if you allow the user to switch between different views in portrait mode, but always display a 7-day view in landscape mode. Default is true.
- `showFirstDayOfWeekFirst`: Defines whether, when in week view, the first day of the week (as set via `firstDayOfWeek`) should also be displayed as the first day on the left-hand side. Example: If the current weekday is Wednesday and this option is enabled, the week view will start with the first day of the week, not with the current day. Default is false.
- `showCurrentTimeFirst`: Defines whether `WeekView` will automatically scroll to the current time when it is first displayed. Default is false.

### Header ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `headerRowTextColor`: The text color of the header row.
- `headerRowBackgroundColor`: The background color of the header row.
- `headerRowPadding`: The padding within the header row. Default is 10px.
- `headerRowTextSize`: The padding within the header row. Default is 12sp.
- `todayHeaderTextColor`: The text color of the current day in the days row.
- `singleLineHeader`: Defines whether the date header can span multiple lines. Default is true.

### Header bottom line ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `showHeaderRowBottomLine`: Defines whether a horizontal line will be displayed below the header row. Default is `false`.
- `headerRowBottomLineColor`: Defines the color that is used for the horizontal line below the header row.
- `headerRowBottomLineWidth`: Defines the stroke width of the horizontal line below the header row. Default is 1px.

### Time column ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `timeColumnTextColor`: The color of the hour text in the time column.
- `timeColumnBackgroundColor`: The background of the time column which is displayed on the left-hand side.
- `timeColumnPadding`: The start and end padding of the hour text in the time column.
- `timeColumnTextSize`: The text size used for text in the time column.
- `showTimeColumnHourSeparator`: Defines whether the horizontal hour separators shown in the calendar view are also displayed in the time column.
- `showMidnightHour`: Defines whether the timestamp for the midnight hour (12 AM) will be displayed. This is only considered if `showTimeColumnHourSeparator` is also set to `true`.
- `timeColumnHoursInterval`: Defines the interval in which timestamps will be displayed. For instance, setting it to `2` will only display every second timestamp.

### Time column separator ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `showTimeColumnSeparator`: Defines whether a vertical line is displayed between the time column and the events area. Default is false.
- `timeColumnSeparatorColor`: The color of the time column separator.
- `timeColumnSeparatorStrokeWidth`: The stroke width of the time column separator. Default is 1px.

### Time range
- `minHour`: Defines the minimum hour that is displayed for each day. The value must be larger or equal to 0, and smaller than `maxHour`. 
- `maxHour`: Defines the maximum hour that is displayed for each day. The value must be smaller or equal to 24, and larger than `minHour`. 

### Event chips ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `eventCornerRadius`: Defines the corner radius of event chips. Default is 0px.
- `eventTextSize`: The size of text in the event chip. Default is 12sp.
- `allDayEventTextSize`: The size of text in all-day event chips. If no value is set, the text size  of normal events is used.
- `eventTextColor`: The color of the event title and location in the event chip. Default is black.
- `eventPadding`: The gap between the event title and the border of its event chip. Default is 8px.
- `defaultEventColor`: The default color to be used for the event chips.

### Event margins ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `columnGap`: The horizontal gap between individual days. Default is 10px.
- `overlappingEventGap`: The horizontal gap between events that occur concurrently. Default is 0px.
- `eventMarginVertical`: The vertical gap between back-to-back events. Default is 3px.
- `singleDayHorizontalMargin`: The start and end margin of events in a single day. This value is only applied in day view. Default is 0px.

### Colors
- `dayBackgroundColor`: The background color of the current day, e.g. to emphasize it in a multi-day view.
- `todayBackgroundColor`: The background color of the current day.
- `showDistinctWeekendColor`: Indicates whether weekends should be marked with a distinct color. Default is false.
- `showDistinctPastFutureColor`: Indicates whether distinct background colors should be used for past and future days. Default is false.
- `pastBackgroundColor`: The background color to use for past days. Requires `showDistinctPastFutureColor` to be true.
- `futureBackgroundColor`: The background color to use for future days. Requires `showDistinctPastFutureColor` to be true.
- `pastWeekendBackgroundColor`: The background color of past weekend days. Requires `showDistinctWeekendColor` to be true.
- `futureWeekendBackgroundColor`: The background color of future weekend days. Requires `showDistinctWeekendColor` to be true.

### Hour height
- `hourHeight`: The height with which one hour is displayed. Default is 50dp.
- `minHourHeight`: The minimum height of an hour. This is relevant when the user zooms out. Default is 0dp.
- `maxHourHeight`: The maximum height of an hour. This is relevant when the user zooms in. Default is 250dp.
- `showCompleteDay`: Defines whether the complete day should be displayed in the space available to WeekView. If set, all hours of the day will be displayed.

### Now line ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `showNowLine`: Defines whether a horizontal line should be displayed at the current time. Default is false.
- `nowLineColor`: The color of the now line.
- `nowLineStrikeWidth`: The stroke width of the now line. Default is 5px.

### Now line dot ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `showNowLineDot`: Indicates whether a dot will be displayed at the start of the now line. Default is false.
- `nowLineDotColor`: The color of the now line dot.
- `nowLineDotRadius`: The radius of the now line dot. Default is 16px.

### Hour separators ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `showHourSeparator`: Defines whether horizontal lines should be displayed underneath the event chips to indicate hours. Default is true.
- `hourSeparatorColor`: The color of the horizontal lines that indicate the hours.
- `hourSeparatorHeight`: The height of the horizontal hour lines. Default is 2px.

### Day separators ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `showDaySeparator`: Defines whether vertical lines should be displayed to indicate the end of every day. Default is true.
- `daySeparatorColor`: The color of the vertical day lines.
- `daySeparatorHeight`: The height of the vertical day lines. Default is 2px.

### Scrolling
- `xScrollingSpeed`: Defines scrolling speed factor for horizontal scrolling. Default is 1.0.
- `verticalFlingEnabled`: Defines whether the user can fling vertically. Default is true.
- `horizontalFlingEnabled`: Defines whether the user can fling horizontally. Default is true.
- `horizontalScrollingEnabled`: Defines whether the user can scroll horizontally at all. This can be set to `false` if you want a static calendar view to display a pre-defined time span. Default is true.
- `scrollDuration`: The duration of automatic scrolling in milliseconds. The value determines how fast `WeekView` scrolls to a particular day. Default is 250ms.

## Code

### Calendar configuration
- `int getFirstDayOfWeek()`: Returns the first day of the week as a `Calendar.DAY_OF_WEEK` constant. All possible values can be found [here](https://docs.oracle.com/javase/7/docs/api/java/util/Calendar.html#DAY_OF_WEEK). Default is [Calendar.MONDAY](https://docs.oracle.com/javase/7/docs/api/java/util/Calendar.html#MONDAY).
- `setFirstDayOfWeek(int firstDayOfWeek)`: Sets the first day of the week. Supported values for `firstDayOfWeek` can be found [here](https://docs.oracle.com/javase/7/docs/api/java/util/Calendar.html#DAY_OF_WEEK). 
- `int getNumberOfVisibleDays()`: Returns the number of days that are currently visible.
- `setNumberOfVisibleDays(int numberOfVisibleDays)`: Sets the number of visible days and refreshes `WeekView`.
- `boolean isShowFirstDayOfWeekFirst()`: Returns whether the first day of the week will be displayed first when `WeekView` is drawn for the first time. Default is `false`. This method only takes effect if `WeekView` is set to display 7 or more days at once.
- `setShowFirstDayOfWeekFirst(boolean show)`: Sets whether the first day of the week will be displayed first when `WeekView` is drawn for the first time. This method only takes effect if `WeekView` is set to display more 7 or more days at once.

### Header
- `int getHeaderRowTextColor()`: Returns the text color of day text in the header row.
- `setHeaderRowTextColor(int headerRowTextColor)`: Sets the text color of day text in the header row.
- `int getHeaderRowBackgroundColor()`: Returns the color that is used as the background color of the header row.
- `setHeaderRowBackgroundColor(int headerRowBackgroundColor)`: Sets the color that is used as the background color of the header row.
- `int getHeaderRowPadding()`: Returns the padding (in pixels) that is used above and below the date text displayed in the header row.
- `setHeaderRowPadding(int headerRowPadding)`: Sets the padding (in pixels) that is used above and below the date text displayed in the header row.
- `int getHeaderRowTextSize()`: Returns the text size (in pixels) of day text in the header row.
- `setHeaderRowTextSize(int headerRowTextSize)`: Sets the text size (in pixels) of day text in the header row.
- `int getTodayHeaderTextColor()`: Returns the color of the day header text of the current day.
- `setTodayHeaderTextColor(int todayHeaderTextColor)`: Sets the color of the day header text of the current day.
- `boolean getShowHeaderRowBottomLine()`: Returns whether the a header row bottom line will be displayed.
- `setShowHeaderRowBottomLine(boolean showHeaderRowBottomLine)`: Sets whether the a header row bottom line will be displayed.
- `int getHeaderRowBottomLineColor()`: Returns the color of the header row bottom line. 
- `setHeaderRowBottomLineColor(int headerRowBottomLineColor)`: Sets the color of the header row bottom line.
- `int getHeaderRowBottomLineWidth()`: Returns the width of the header row bottom line.
- `setHeaderRowBottomLineWidth(int headerRowBottomLineWidth)`: Sets the width of the header row bottom line.

### Header bottom line
- `boolean getShowHeaderRowBottomLine()`: Returns whether a horizontal line should be displayed below the header row. Default is `false`.
- `setShowHeaderRowBottomLine(boolean showHeaderRowBottomLine)`: Sets whether a horizontal line should be displayed below the header row.
- `int getHeaderRowBottomLineColor()`: Returns the color that is used for the horizontal line below the header row.
- `setHeaderRowBottomLineColor(int headerRowBottomLineColor)`: Sets the color that is used for the horizontal line below the header row.
- `int getHeaderRowBottomLineWidth()`: Returns the stroke width of the horizontal line below the header row.
- `setHeaderRowBottomLineWidth(int headerRowBottomLineWidth)`: Returns the stroke width of the horizontal line below the header row.

### Time column
- `int getTimeColumnTextColor()`: Returns the text color that is used for hour text in the time column.
- `setTimeColumnTextColor(int timeColumnTextColor)`: Sets the color that is used for hour text in the time column.
- `int getTimeColumnBackgroundColor()`: Returns the background color of the vertical time column.
- `setTimeColumnBackgroundColor(int timeColumnBackgroundColor)`: Sets the background color of the vertical time column.
- `int getTimeColumnPadding()`: Returns the padding (in pixels) that is used before and after the time text displayed in the time column on the left-hand side.
- `setTimeColumnPadding(int timeColumnPadding)`: Sets the padding (in pixels) that is used before and after the time text displayed in the time column on the left-hand side.
- `int getTimeColumTextSize()`: Returns the size of text displayed in the time column.
- `setTimeColumTextSize(int textSize)`: Sets the size of text displayed in the time column.
- `boolean isShowMidnightHour()`: Returns whether the midnight hour (12 AM) is being displayed in the time column.
- `setShowMidnightHour(boolean showMidnightHour)`: Sets whether the midnight hour (12 AM) is being displayed in the time column.
- `boolean showTimeColumnHourSeparator()`: Returns whether hour separators are being displayed in the time column.
- `setShowTimeColumnHourSeparator(boolean show)`: Sets whether hour separators are being displayed in the time column.
- `int getTimeColumnHoursInterval()`: Returns the interval in which timestamps are displayed in the time column.
- `setTimeColumnHoursInterval(int interval)`: Sets the interval in which timestamps are displayed in the time column.

### Time column separator
- `boolean getShowTimeColumnSeparator()`: Returns whether a vertical line is displayed between the time column and the events area.
- `setShowTimeColumnSeparator(boolean showTimeColumnSeparator)`: Sets whether a vertical line is displayed between the time column and the events area.
- `int getTimeColumnSeparatorColor()`: Returns the color used for the time column separator.
- `setTimeColumnSeparatorColor(int timeColumnSeparatorColor)`: Sets the color used for the time column separator.
- `int getTimeColumnSeparatorWidth()`: Returns the stroke width of the time column separator.
- `setTimeColumnSeparatorWidth(int timeColumnSeparatorStrokeWidth)`: Sets the stroke width of the time column separator.

### Time range
- `int getMinHour()`: Returns the minimum hour that is displayed for each day.
- `void setMinHour(int hour)`: Sets the minimum hour that is displayed for each day.
- `int getMaxHour()`: Returns the maximum hour that is displayed for each day.
- `void setMaxHour(int hour)`: Sets the maximum hour that is displayed for each day.

### Event chips
- `int getEventCornerRadius()`: Returns the corner radius of event chips.
- `setEventCornerRadius(int eventCornerRadius)`: Sets the corner radius (in pixels) of event chips.
- `int getEventTextSize()`: Returns the text size of the event title in pixels.
- `setEventTextSize(int eventTextSize)`: Sets the text size of the event title in pixels.
- `int getAllDayEventTextSize()`: Returns the text size of the title of all-day events in pixels.
- `setAllDayEventTextSize(int allDayEventTextSize)`: Sets the text size of the title of all-day events in pixels.
- `int getEventTextColor()`: Returns the text color of the event title.
- `setEventTextColor(int eventTextColor)`: Sets the text color of the event title.
- `int getEventPadding()`: Returns the padding within an event chip in pixels.
- `setEventPadding(int eventPadding)`: Sets the padding within an event chip in pixels.
- `int getDefaultEventColor()`: Returns the default color of the event chips.
- `setDefaultEventColor(int defaultEventColor)`: Sets the default color of the event chips.

### Event margins
- `int getColumnGap()`: Returns the gap between the events of adjacent days in pixels.
- `setColumnGap(int columnGap)`: Sets the gap between the events of adjacent days in pixels and refreshes `WeekView`.
- `int getOverlappingEventGap()`: Returns the gap (in pixels) between events that occur concurrently.
- `setOverlappingEventGap(int overlappingEventGap)`: Sets the gap (in pixels) between events that occur concurrently.
- `int getEventMarginVertical()`: Returns the vertical margin (in pixels) between back-to-back events.
- `setEventMarginVertical(int eventMarginVertical)`: Sets the vertical margin (in pixels) between back-to-back events.
- `int getEventMarginHorizontal()`: Returns the start and end margin of an event chip.
- `setEventMarginHorizontal(int eventMarginHorizontal)`: Sets the start and end margin of an event chip.

### Colors
- `int getDayBackgroundColor()`: Returns the color that is used as the background of a day.
- `setDayBackgroundColor(int dayBackgroundColor)`: Returns the color that is used as the background of a day.
- `int getTodayBackgroundColor()`: Returns the color that is used as the background of the _current_ day.
- `setTodayBackgroundColor(int todayBackgroundColor)`: Returns the color that is used as the background of the _current_ day.
- `boolean isShowDistinctWeekendColor()`: Returns whether weekends should have a background color different from the normal day background.
- `setShowDistinctWeekendColor(boolean showDistinctWeekendColor)`: Sets whether weekends should have a background color different from the normal day background.
- `boolean isShowDistinctPastFutureColor()`: Returns whether past and future days should have two different background colors.
- `setShowDistinctPastFutureColor(boolean showDistinctPastFutureColor)`: Sets whether past and future days should have two different background colors.

### Hour height
- `int getHourHeight()`: Returns the current height of one hour in pixels.
- `setHourHeight(int hourHeight)`: Sets the height of one hour in pixels and refreshes `WeekView`.
- `int getMinHourHeight()`: Returns the minimum hour height in pixels.
- `setMinHourHeight(int minHourHeight)`: Sets the minimum hour height in pixels and refreshes `WeekView`.
- `int getMaxHourHeight()`: Returns the maximum hour height in pixels.
- `setMaxHourHeight(int maxHourHeight)`: Sets the maximum hour height in pixels and refreshes `WeekView`.
- `boolean isShowCompleteDay()`: Returns whether the complete day (that is: all of the day’s hours) is being displayed.
- `setShowCompleteDay(boolean showCompleteDay)`: Sets whether the complete day is being displayed.

### Now line
- `boolean isShowNowLine()`: Returns whether the now line should be displayed. 
- `setShowNowLine(boolean showNowLine)`: Sets whether the now line should be displayed. 
- `int getNowLineColor()`: Returns the color of the now line.
- `setNowLineColor(int nowLineColor)`: Sets the color of the now line.
- `int getNowLineStrokeWidth()`: Returns the stroke width of the now line.
- `setNowLineStrokeWidth(int nowLineStrokeWidth)`: Sets the stroke width of the now line.

## Now line dot
- `boolean isShowNowLineDot()`: Returns whether the dot on the left-hand side of the now line is displayed.
- `setShowNowLineDot(boolean showNowLineDot)`: Sets whether the dot on the left-hand side of the now line is displayed.
- `int getNowLineDotColor()`: Returns the color of the dot on the left-hand side of the now line.
- `setNowLineDotColor(int nowLineDotColor)`: Sets the color of the dot on the left-hand side of the now line.
- `int getNowLineDotRadius()`: Returns the radius of the dot on the left-hand side of the now line.
- `setNowLineDotRadius(int nowLineDotRadius)`: Sets the radius of the dot on the left-hand side of the now line.

### Hour separators
- `boolean showHourSeparators()`: Returns whether horizontal hour separator lines should be displayed. 
- `setShowHourSeparators(boolean showHourSeparators)`: Sets whether hour separators should be displayed. 
- `int getHourSeparatorColor()`: Returns the color that is used for the hour separator lines within each day.
- `setHourSeparatorColor(int hourSeparatorColor)`: Sets the color that is used for the hour separator lines within each day.
- `int getHourSeparatorStrokeWidth()`: Returns the stroke width of the hour separator lines in pixels.
- `setHourSeparatorStrokeWidth(int hourSeparatorWidth)`: Sets the stroke width of the hour separator lines in pixels.

### Day separators
- `boolean showDaySeparators()`: Returns whether vertical day separator lines should be displayed. 
- `setShowDaySeparators(boolean showDaySeparators)`: Sets whether day separators should be displayed. 
- `int getDaySeparatorColor()`: Returns the color that is used for the day separator lines.
- `setDaySeparatorColor(int daySeparatorColor)`: Sets the color that is used for the day separator lines.
- `int getDaySeparatorStrokeWidth()`: Returns the stroke width of the day separator lines in pixels.
- `setDaySeparatorStrokeWidth(int daySeparatorWidth)`: Sets the stroke width of the day separator lines in pixels.

### Scrolling
- `float getXScrollingSpeed()`: Returns the scrolling speed factor for horizontal scrolling.
- `setXScrollingSpeed(float xScrollingSpeed)`: Sets the scrolling speed factor for horizontal scrolling.
- `boolean isVerticalFlingEnabled()`: Returns whether vertical flinging is enabled.
- `setVerticalFlingEnabled(boolean enabled)`: Sets whether vertical flinging is enabled.
- `boolean isHorizontalFlingEnabled()`: Returns whether horizontal flinging is enabled.
- `setHorizontalFlingEnabled(boolean enabled)`: Sets whether horizontal flinging is enabled.
- `boolean isHorizontalScrollingEnabled()`: Returns whether the user can scroll horizontally at all. 
- `setHorizontalScrollingEnabled(boolean enabled)`: Sets whether horizontal scrolling is enabled. This can be set to `false` if you want a static calendar view to display a pre-defined time span.
- `int getScrollDuration()`: Returns the scroll duration. This affects the speed at which `WeekView` snaps to the closest day after scrolling horizontally.
- `setScrollDuration(int scrollDuration)`: Sets the scroll duration.

### Date range
- `Calendar getMinDate()`: Returns the minimum date that the calendar will scroll to, or null if no minimum date was set. 
- `setMinDate(Calendar minDate)`: Sets the minimum date that the calendar will scroll to. If a maximum date is set, the minimum date must be before it.
- `Calendar getMaxDate()`: Returns the maximum date that the calendar will scroll to, or null if no maximum date was set. 
- `setMaxDate(Calendar maxDate)`: Sets the maximum date that the calendar will scroll to. If a minimum date is set, the maximum date must be after it.