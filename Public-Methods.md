`WeekView` possesses the following public properties and methods. 

### Properties
These properties are getter and setter methods when called from Java.
- `firstVisibleDate: Calendar?`: Returns the first visible date in `WeekView`. 
- `lastVisibleDate: Calendar?`: Returns the last visible date in `WeekView`. 
- `firstVisibleHour: Double`: Returns the first hour that is visible on the screen.
- `minDate: Calendar?`: Returns the minimum date that the calendar will scroll to, or null if no minimum date was set. 
- `maxDate: Calendar?`: Returns the maximum date that the calendar will scroll to, or null if no maximum date was set. 
- `typeface: Typeface`: Returns the typeface used for events, time labels and date labels.

### Methods
- `goToToday()`: Scrolls to the beginning of the current date.
- `goToCurrentTime()`: Scrolls to the current time. 
- `goToDate(date: Calendar)`: Scrolls to the specified date.
- `notifyDataSetChanged()`: Notifies `WeekView` that the list of events has been updated. `WeekView` will refresh and load the new events via its associated `OnMonthChangeListener`.
- `goToHour(hour: Int)`: Scrolls to the specified hour on the currently displayed date
