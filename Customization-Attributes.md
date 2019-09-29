Many aspects of `WeekView` and the individual event chips can be customized – both in XML as well as in code.

## XML attributes

### Calendar configuration ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `firstDayOfWeek`: The first day of the week. Possible values: `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, `sunday`. Default is `monday`.
- `numberOfVisibleDays`: The number of days that are visible. Default is 3.
- `restoreNumberOfVisibleDays`: Defines whether `WeekView` should restore the number of visible days on configuration changes. This is useful if you allow the user to switch between different views in portrait mode, but always display a 7-day view in landscape mode. Default is true.
- `showFirstDayOfWeekFirst`: Defines whether, when in week view, the first day of the week (as set via `firstDayOfWeek`) should also be displayed as the first day on the left-hand side. Example: If the current weekday is Wednesday and this option is enabled, the week view will start with the first day of the week, not with the current day. Default is `false`.
- `showCurrentTimeFirst`: Defines whether `WeekView` will automatically scroll to the current time when it is first displayed. Default is false.

### Header ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `headerRowTextColor`: The text color of the header row.
- `headerRowBackgroundColor`: The background color of the header row.
- `headerRowPadding`: The padding within the header row. Default is 10dp.
- `headerRowTextSize`: The padding within the header row. Default is 12sp.
- `todayHeaderTextColor`: The text color of the current day in the days row.
- `singleLineHeader`: Defines whether the date header can span multiple lines. Default is `true`.

### Header bottom line ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `showHeaderRowBottomLine`: Defines whether a horizontal line will be displayed below the header row. Default is `false`.
- `headerRowBottomLineColor`: Defines the color that is used for the horizontal line below the header row.
- `headerRowBottomLineWidth`: Defines the stroke width of the horizontal line below the header row. Default is 1dp.

### Time column ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `timeColumnTextColor`: The color of the hour text in the time column.
- `timeColumnBackgroundColor`: The background of the time column which is displayed on the left-hand side.
- `timeColumnPadding`: The start and end padding of the hour text in the time column.
- `timeColumnTextSize`: The text size used for text in the time column.
- `showTimeColumnHourSeparator`: Defines whether the horizontal hour separators shown in the calendar view are also displayed in the time column. Default is `false`.
- `showMidnightHour`: Defines whether the timestamp for the midnight hour (12 AM) will be displayed. This is only considered if `showTimeColumnHourSeparator` is also set to `true`.
- `timeColumnHoursInterval`: Defines the interval in which timestamps will be displayed. For instance, setting it to `2` will only display every second timestamp.

### Time column separator ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `showTimeColumnSeparator`: Defines whether a vertical line is displayed between the time column and the events area. Default is `false`.
- `timeColumnSeparatorColor`: The color of the time column separator.
- `timeColumnSeparatorStrokeWidth`: The stroke width of the time column separator. Default is 1dp.

### Time range
- `minHour`: Defines the minimum hour that is displayed for each day. The value must be larger or equal to 0, and smaller than `maxHour`. Default is `0`.
- `maxHour`: Defines the maximum hour that is displayed for each day. The value must be smaller or equal to 24, and larger than `minHour`. Default is `24`.

### Event chips ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `eventCornerRadius`: Defines the corner radius of event chips. Default is 0dp.
- `eventTextSize`: The size of text in the event chip. Default is 12sp.
- `allDayEventTextSize`: The size of text in all-day event chips. If no value is set, the text size  of normal events is used.
- `adaptiveEventTextSize`: Defines whether the text inside an event chip should be scaled dynamically to fit. Default is `false`.
- `eventTextColor`: The color of the event title and location in the event chip. Default is black.
- `eventPaddingHorizontal`: The inner horizontal padding of an event chip. Default is 8dp.
- `eventPaddingVertical`: The inner vertical padding of an event chip. Default is 8dp.
- ~`eventPadding`~: _Deprecated. Use `eventPaddingHorizontal` and `eventPaddingVertical`._
- `defaultEventColor`: The default color to be used for the event chips.

### Event margins ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `columnGap`: The horizontal gap between individual days. Default is 10dp.
- `overlappingEventGap`: The horizontal gap between events that occur concurrently. Default is 0dp.
- `eventMarginVertical`: The vertical gap between back-to-back events. Default is 3dp.
- `singleDayHorizontalMargin`: The start and end margin of events in a single day. This value is only applied in day view. Default is 0dp.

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
- `showNowLine`: Defines whether a horizontal line should be displayed at the current time. Default is `false`.
- `nowLineColor`: The color of the now line.
- `nowLineStrikeWidth`: The stroke width of the now line. Default is 5dp.

### Now line dot ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `showNowLineDot`: Indicates whether a dot will be displayed at the start of the now line. Default is `false`.
- `nowLineDotColor`: The color of the now line dot.
- `nowLineDotRadius`: The radius of the now line dot. Default is 16dp.

### Hour separators ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `showHourSeparator`: Defines whether horizontal lines should be displayed underneath the event chips to indicate hours. Default is `true`.
- `hourSeparatorColor`: The color of the horizontal lines that indicate the hours.
- `hourSeparatorHeight`: The height of the horizontal hour lines. Default is 2dp.

### Day separators ([what is that?](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature))
- `showDaySeparator`: Defines whether vertical lines should be displayed between dates. Default is `true`.
- `daySeparatorColor`: The color of the vertical day lines.
- `daySeparatorHeight`: The height of the vertical day lines. Default is 2dp.

### Scrolling
- `xScrollingSpeed`: Defines scrolling speed factor for horizontal scrolling. Default is `1.0`.
- `verticalFlingEnabled`: Defines whether the user can fling vertically. Default is `true`.
- `horizontalFlingEnabled`: Defines whether the user can fling horizontally. Default is `true`.
- `horizontalScrollingEnabled`: Defines whether the user can scroll horizontally at all. This can be set to `false` if you want a static calendar view to display a pre-defined time span. Default is `true`.
- `scrollDuration`: The duration (in milliseconds) of automatic scrolling in milliseconds. The value determines how fast `WeekView` scrolls to a particular day. Default is `250`.

---

## Code

**Note**: These properties are getter and setter methods when called from Java.

### Calendar configuration
- `firstDayOfWeek: Int`: Returns the first day of the week as a `Calendar.DAY_OF_WEEK` constant. All possible values can be found [here](https://docs.oracle.com/javase/7/docs/api/java/util/Calendar.html#DAY_OF_WEEK). Default is [Calendar.MONDAY](https://docs.oracle.com/javase/7/docs/api/java/util/Calendar.html#MONDAY).
- `numberOfVisibleDays: Int`: Returns the number of days that are currently visible.
- `isShowFirstDayOfWeekFirst: Boolean`: Returns whether the first day of the week will be displayed first when `WeekView` is drawn for the first time. Default is `false`. This only has an effect if `WeekView` is set to display 7 or more days at once.

### Header
- `headerRowTextColor: Int`: Returns the text color of day text in the header row.
- `headerRowBackgroundColor: Int`: Returns the color that is used as the background color of the header row.
- `headerRowPadding: Int`: Returns the padding (in pixels) that is used above and below the date text displayed in the header row.
- `headerRowTextSize: Int`: Returns the text size (in pixels) of day text in the header row.
- `todayHeaderTextColor: Int`: Returns the color of the day header text of the current day.
- `isShowHeaderRowBottomLine: Int`: Returns whether the a header row bottom line will be displayed.
- `headerRowBottomLineColor: Int`: Returns the color of the header row bottom line. 
- `headerRowBottomLineWidth: Int`: Returns the width of the header row bottom line.

### Header bottom line
- `isShowHeaderRowBottomLine: Boolean`: Returns whether a horizontal line should be displayed below the header row. Default is `false`.
- `headerRowBottomLineColor: Int`: Returns the color that is used for the horizontal line below the header row.
- `headerRowBottomLineWidth: Int`: Returns the stroke width of the horizontal line below the header row.

### Time column
- `timeColumnTextColor: Int`: Returns the text color that is used for hour text in the time column.
- `timeColumnBackgroundColor: Int`: Returns the background color of the vertical time column.
- `timeColumnPadding: Int`: Returns the padding (in pixels) that is used before and after the time text displayed in the time column on the left-hand side.
- `timeColumnTextSize: Int`: Returns the size of text displayed in the time column.
- `isShowMidnightHour: Boolean`: Returns whether the midnight hour (12 AM) is being displayed in the time column.
- `isShowTimeColumnHourSeparator: Boolean`: Returns whether hour separators are being displayed in the time column.
- `timeColumnHoursInterval: Int`: Returns the interval in which timestamps are displayed in the time column.

### Time column separator
- `isShowTimeColumnSeparator: Boolean`: Returns whether a vertical line is displayed between the time column and the events area.
- `timeColumnSeparatorColor: Int`: Returns the color used for the time column separator.
- `timeColumnSeparatorWidth: Int`: Returns the stroke width of the time column separator.

### Time range
- `minHour: Int`: Returns the minimum hour that is displayed for each day.
- `maxHour: Int`: Returns the maximum hour that is displayed for each day.

### Event chips
- `eventCornerRadius: Int`: Returns the corner radius of event chips.
- `eventTextSize: Int`: Returns the text size of the event title in pixels.
- `allDayEventTextSize: Int`: Returns the text size of the title of all-day events in pixels.
- `eventTextColor: Int`: Returns the text color of the event title.
- ~`eventPaddingHorizontal: Int`~: Returns the horizontal padding within an event chip in pixels.
- ~`eventPaddingVertical: Int`~: Returns the vertical padding within an event chip in pixels.
- ~`eventPadding: Int`~: _Deprecated. Use `eventPaddingHorizontal` and `eventPaddingVertical`._
- `defaultEventColor: Int`: Returns the default color of the event chips.

### Event margins
- `columnGap: Int`: Returns the gap between the events of adjacent days in pixels.
- `overlappingEventGap: Int`: Returns the gap (in pixels) between events that occur concurrently.
- `eventMarginVertical: Int`: Returns the vertical margin (in pixels) between back-to-back events.
- `eventMarginHorizontal: Int`: Returns the start and end margin of an event chip.

### Colors
- `dayBackgroundColor: Int`: Returns the color that is used as the background of a day.
- `todayBackgroundColor: Int`: Returns the color that is used as the background of the _current_ day.
- `isShowDistinctWeekendColor: Boolean`: Returns whether weekends should have a background color different from the normal day background.
- `isShowDistinctPastFutureColor: Boolean`: Returns whether past and future days should have two different background colors.

### Hour height
- `hourHeight: Int`: Returns the current height of one hour in pixels.
- `minHourHeight: Int`: Returns the minimum hour height in pixels.
- `maxHourHeight: Int`: Returns the maximum hour height in pixels.
- `isShowCompleteDay: Boolean`: Returns whether the complete day (that is: all of the day’s hours) is being displayed.

### Now line
- `isShowNowLine: Boolean`: Returns whether the now line should be displayed. 
- `nowLineColor: Int`: Returns the color of the now line.
- `nowLineStrokeWidth: Int`: Returns the stroke width of the now line.

## Now line dot
- `isShowNowLineDot: Boolean`: Returns whether the dot on the left-hand side of the now line is displayed.
- `nowLineDotColor: Int`: Returns the color of the dot on the left-hand side of the now line.
- `nowLineDotRadius: Int`: Returns the radius of the dot on the left-hand side of the now line.

### Hour separators
- `isShowHourSeparators: Boolean`: Returns whether horizontal hour separator lines should be displayed. 
- `hourSeparatorColor: Int`: Returns the color that is used for the hour separator lines within each day.
- `hourSeparatorStrokeWidth: Int`: Returns the stroke width of the hour separator lines in pixels.

### Day separators
- `isShowDaySeparators: Boolean`: Returns whether vertical day separator lines should be displayed. 
- `daySeparatorColor: Int`: Returns the color that is used for the day separator lines.
- `daySeparatorStrokeWidth: Int`: Returns the stroke width of the day separator lines in pixels.

### Scrolling
- `xScrollingSpeed: Float`: Returns the scrolling speed factor for horizontal scrolling.
- `isVerticalFlingEnabled: Boolean`: Returns whether vertical flinging is enabled.
- `isHorizontalFlingEnabled: Boolean`: Returns whether horizontal flinging is enabled.
- `isHorizontalScrollingEnabled: Boolean`: Returns whether the user can scroll horizontally at all. This can be set to `false` if you want a static calendar view to display a pre-defined time span.
- `scrollDuration: Int`: Returns the scroll duration (in milliseconds). This affects the speed at which `WeekView` snaps to the closest day after scrolling horizontally.

### Date range
- `minDate: Calendar?`: Returns the minimum date that the calendar will scroll to, or null if no minimum date was set. 
- `maxDate: Calendar?`: Returns the maximum date that the calendar will scroll to, or null if no maximum date was set. 