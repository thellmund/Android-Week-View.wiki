The following methods can be called on `WeekView`. 
- `Calendar getFirstVisibleDay()`: Returns the first visible day in the `WeekView`. 
- `Calendar getLastVisibleDay()`: Returns the last visible day in the `WeekView`. 
- `goToToday()`: Scrolls to the beginning of the current day.
- `goToCurrentTime()`: Scrolls to the current time. 
- `goToDate(Calendar date)`: Scrolls to the specified date.
- `notifyDataSetChanged()`: Notifies `WeekView` that the list of events has been updated. `WeekView` will refresh and load the new events via its associated `WeekViewLoader`.
- `goToHour(int hour)`: Scrolls to the specified hour on the currently displayed date