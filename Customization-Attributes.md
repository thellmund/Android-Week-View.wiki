Many aspects of `WeekView` and the individual event chips can be customized – both in XML as well as in code.

## XML attributes

- `allDayEventHeight`: All-day events are displayed in a header row at the top. This attributes specifies their height. If not set, these events will be set to the height of their content.
- `columnGap`: The horizontal gap between individual days.
- `dayBackgroundColor`: The background color of the current day, e.g. to emphasize it in a multi-day view.
- `eventMarginVertical`: The vertical gap between back-to-back events.
- `eventPadding`: The gap between the event title and the border of its event chip. 
- `eventTextColor`: The color of the event title and location in the event chip.
- `eventTextSize`: The size of text in the event chip.
- `firstDayOfWeek`: The first day of the week. Default is Monday.
- `headerColumnBackground`: The background of the time column which is displayed on the left-hand side.
- `headerColumnPadding`
- `headerColumnTextColor`: The color of the hour text in the time column.
- `headerRowBackgroundColor`: The background color of the header row which runs at the top of `WeekView`.
- `headerRowPadding`: The padding within the header row.
- `hourHeight`: The height with with one hour is displayed. Default is 50dp.
- `hourSeparatorColor`: The color of the horizontal lines that indicate the hours.
- `hourSeparatorHeight`: The height of the horizontal hour lines.
- `noOfVisibleDays`: The number of days that are visible. Default is 3.
- `overlappingEventGap`: The horizontal gap between events that occur concurrently.
- `textSize`: The text size used for text in the time column and the days row, which contains the currently displayed days.
- `todayBackgroundColor`: The background color of the current day.
- `todayHeaderTextColor`: The text color of the current day in the days row.
- `showDistinctPastFutureColor`: Indicates whether distinct background colors should be used for past and future days. Default is false.
- `futureBackgroundColor`: The background color to use for future days. Requires `showDistinctPastFutureColor` to be true.
- `pastBackgroundColor`: The background color to use for past days. Requires `showDistinctPastFutureColor` to be true.
- `showDistinctWeekendColor`: Indicates whether weekends should be marked with a distinct color. Default is false.
- `futureWeekendBackgroundColor`: The background color of future weekend days. Requires `showDistinctWeekendColor` to be true.
- `pastWeekendBackgroundColor`: The background color of past weekend days. Requires `showDistinctWeekendColor` to be true.
- `showNowLine`: Indicates whether a horizontal line should be displayed at the current time. Default is false.
- `nowLineColor`: The color of the now line. 
- `nowLineThickness`: The height of the now line.
- `scrollDuration`: The duration of automatic scrolling. The value determines how fast `WeekView` scrolls to a particular day.

## Code
- `int getNumberOfVisibleDays()`: Returns the number of days that are currently visible.
- `setNumberOfVisibleDays(int numberOfVisibleDays)`: Sets the number of visible days and refreshes `WeekView`.
- `int getHourHeight()`: Returns the current height of one hour in pixels.
- `setHourHeight(int hourHeight)`: Sets the height of one hour in pixels and refreshes `WeekView`.
- `int getColumnGap()`: Returns the gap between the events of adjacent days in pixels.
- `setColumnGap(int columnGap)`: Sets the gap between the events of adjacent days in pixels and refreshes `WeekView`.
- `int getFirstDayOfWeek()`: Returns the first day of the week as a `Calendar.DAY_OF_WEEK` constant. All possible values can be found [here](https://docs.oracle.com/javase/7/docs/api/java/util/Calendar.html#DAY_OF_WEEK). Default is [Calendar.MONDAY](https://docs.oracle.com/javase/7/docs/api/java/util/Calendar.html#MONDAY).
- `setFirstDayOfWeek(int firstDayOfWeek)`: Sets the first day of the week. Supported values for `firstDayOfWeek` can be found [here](https://docs.oracle.com/javase/7/docs/api/java/util/Calendar.html#DAY_OF_WEEK). This method only takes effect if `WeekView` is set to display more than 6 days at once.
- `boolean isShowFirstDayOfWeekFirst()`: Returns whether the first day of the week will be displayed first when `WeekView` is drawn for the first time. Default is `false`.
- `setShowFirstDayOfWeekFirst(boolean show)`: Sets whether the first day of the week will be displayed first when `WeekView` is drawn for the first time. 
- `int getTextSize()`: Returns the text size (in pixels) that is used for displaying the dates in the header row and the time in the time column on the left-hand side.
- `setTextSize(int textSize)`: Sets the text size (in pixels) that is used for displaying the dates in the header row and the time in the time column on the left-hand side.
- `int getHeaderColumnPadding()`: Returns the padding (in pixels) that is used before and after the time text displayed in the time column on the left-hand side.
- `setHeaderColumnPadding(int headerColumnPadding)`: Sets the padding (in pixels) that is used before and after the time text displayed in the time column on the left-hand side.
- `int getHeaderRowPadding()`: Returns the padding (in pixels) that is used above and below the date text displayed in the header row.
- `setHeaderRowPadding(int headerRowPadding)`: Sets the padding (in pixels) that is used above and below the date text displayed in the header row.
- `int getHeaderRowBackgroundColor()`: Returns the color that is used as the background color of the header row.
- `setHeaderRowBackgroundColor(int headerRowBackgroundColor)`: Sets the color that is used as the background color of the header row.
- `boolean getShowHeaderRowBottomLine()`: Returns whether a horizontal line should be displayed below the header row. Default is `false`.
- `setShowHeaderRowBottomLine(boolean showHeaderRowBottomLine)`: Sets whether a horizontal line should be displayed below the header row.
- `int getHeaderRowBottomLineColor()`: Returns the color that is used for the horizontal line below the header row.
- `setHeaderRowBottomLineColor(int headerRowBottomLineColor)`: Sets the color that is used for the horizontal line below the header row.
- `int getHeaderRowBottomLineWidth()`: Returns the stroke width of the horizontal line below the header row.
- `setHeaderRowBottomLineWidth(int headerRowBottomLineWidth)`: Returns the stroke width of the horizontal line below the header row.
- `int getDayBackgroundColor()`: Returns the color that is used as the background of a day.
- `setDayBackgroundColor(int dayBackgroundColor)`: Returns the color that is used as the background of a day.
- `int getHourSeparatorColor()`: Returns the color that is used for the hour separator lines within each day.
- `setHourSeparatorColor(int hourSeparatorColor)`: Sets the color that is used for the hour separator lines within each day.
- `int getTodayBackgroundColor()`: Returns the color that is used as the background of the _current_ day.
- `setTodayBackgroundColor(int todayBackgroundColor)`: Returns the color that is used as the background of the _current_ day.

_Incomplete. Will be updated shortly._


