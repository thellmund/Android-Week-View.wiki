## Getting started with Week View 4

Add the JitPack repository to your project-level `build.gradle` file.

```groovy
allprojects {
  repositories {
    // your other repositories ...
    maven { url 'https://jitpack.io' }
  }
}
```

Then, add the dependency for `WeekView` to your module-level `build.gradle` file.

```groovy
// The latest stable release
implementation 'com.github.thellmund.Android-Week-View:core:4.1.6'
```

If you use [JodaTime](https://github.com/dlew/joda-time-android), the [Java 8 Date API (JSR310)](https://www.oracle.com/technetwork/articles/java/jf14-date-time-2125367.html) or [ThreeTenABP](https://github.com/JakeWharton/ThreeTenABP), you can add the following additional dependencies to use `LocalDate` and `LocalDateTime` instead of `Calendar`.

```groovy
// JodaTime
implementation 'com.github.thellmund.Android-Week-View:jodatime:4.1.6'

// JSR310 (requires API 26 or higher)
implementation 'com.github.thellmund.Android-Week-View:jsr310:4.1.6'

// ThreeTenABP
implementation 'com.github.thellmund.Android-Week-View:threetenabp:4.1.6'
```

## Usage

The following steps are necessary to use `WeekView`: 
1. Add `WeekView` to your XML layout file
2. Make your data class implement `WeekViewDisplayable`
3. Get a reference to `WeekView`
4. Provide events to `WeekView`
5. Interact with `WeekView`

Finally, I recommend to become familiar with the [WeekView nomenclature](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature).

---

#### 1. Add `WeekView` to your layout

You need to add a `WeekView` in your XML layout file. You can customize the appearance [with these attributes](https://github.com/thellmund/Android-Week-View/wiki/Customization-Attributes). 

**Tip**: Whenever you make changes, the layout preview in Android Studio will update automatically.

```xml
<com.alamkanak.weekview.WeekView
  android:id="@+id/weekView"
  android:layout_width="match_parent"
  android:layout_height="match_parent"
  app:defaultEventColor="@color/primaryColor"
  app:eventTextColor="@color/white"
  app:timeColumnTextSize="12sp"
  app:hourHeight="60dp"
  app:timeColumnPadding="8dp"
  app:timeColumnTextColor="@color/light_blue"
  app:timeColumnBackgroundColor="@color/white"
  app:headerRowPadding="12dp"
  app:columnGap="8dp"
  app:numberOfVisibleDays="3"
  app:headerRowBackgroundColor="@color/light_gray"
  app:dayBackgroundColor="@color/white"
  app:todayBackgroundColor="@color/light_blue" />
```

---

### 2. Make your data class implement `WeekViewDisplayable`

Imagine you have a data class `Event` that you want to display in `WeekView`. To do so, you need to make it implement `WeekViewDisplayable<T>`. In `toWeekViewEvent()`, you need to build a `WeekViewEvent<T>` by using `WeekViewEvent.Style.Builder` and `WeekViewEvent.Builder`.

```kotlin
data class Event(
  val id: Long,
  val title: String,
  val startTime: Calendar,
  val endTime: Calendar,
  val location: String,
  val color: Int,
  val isAllDay: Boolean,
  val isCanceled: Boolean
) : WeekViewDisplayable<Event> {

  override fun toWeekViewEvent(): WeekViewEvent<Event> {
    // Build the styling of the event, for instance background color and strike-through
    val style = WeekViewEvent.Style.Builder()
      .setBackgroundColor(color)
      .setTextStrikeThrough(isCanceled)
      .build()

    // Build the WeekViewEvent via the Builder
    return WeekViewEvent.Builder<Event>(this)
      .setId(id)
      .setTitle(title)
      .setStartTime(startTime)
      .setEndTime(endTime)
      .setLocation(location)
      .setAllDay(isAllDay)
      .setStyle(style)
      .build()
  }

}
```

---

#### 3. Get a reference to `WeekView`

To get a reference to `WeekView`, you can use the following code in your Activity/Fragment/View. Since `WeekView` is generic, we use `WeekView<Event>` because the events that will be displayed are of type `Event`. 

```kotlin
// This can be an Activity, Fragment or View
class MyFragment : Fragment() {
  private val weekView: WeekView<Event> by lazy {
    requireActivity().findViewById<WeekView<Event>>(R.id.weekView)
  }
  
  // ...
}
```

**Note**: Kotlin offers [synthetic properties](https://kotlinlang.org/docs/tutorials/android-plugin.html) that allow you to directly access views. `WeekView` does **not** work with those, as they provide no way to specify the type of the generic.

---

### 4. Provide events to `WeekView`

Once you have loaded the events that you want to display, you need to provide them to `WeekView` by calling `submit()`. 

```kotlin
val events: List<WeekViewDisplayable<Event>> = loadEvents()
weekView.submit(events)
```

If you have a large amount of events to show, you don’t want to load all of them at once. Instead, you only want to load the events that need to be displayed. `WeekView` supports this: You can implement `setOnLoadMoreListener()` to be notified whenever `WeekView` needs to fetch events for a new period. `WeekView` will request events in such a way that it always has events for the previous, current and next month loaded. 

Imagine you use a ViewModel to fetch events for a certain period from a database. The database performs the event fetching asynchronously in the background. You might end up with something like this: 

```kotlin
class MyViewModel : ViewModel() {
  val database = MyDatabase()
  val events = MutableLiveData<List<Event>>()
  
  fun fetchEvents(startDate: Calendar, endDate: Calendar) {
    // The database fetches the events asynchronously and uses a callback 
    // to return the results
    database.fetchEvents(startDate, endDate) { results ->
      events.value = newEvents
    }
  }
}

class MyFragment : Fragment() {
  val viewModel = MyViewModel()
  
  fun onActivityCreated(savedInstanceState: Bundle?) {
    super.onActivityCreated(savedInstanceState)
    viewModel.events.observe(viewLifecycleOwner, Observer {
      weekView.submit(it)
    })
  }
  
  fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    weekView.setOnLoadMoreListener { startDate, endDate -> 
      viewModel.fetchEvents(startDate, endDate) 
    }
  }
}
```

As you can see, `MyViewModel` fetches events whenever the `OnLoadMoreListener` is called. The fetched events are then displayed in `WeekView` via `submit()`.

**Note**: If you use JodaTime, JSR310 or ThreeTenABP, you can use `setOnLoadMoreListener()` with the respective `LocalDate` classes: 

```kotlin
weekView.onLoadMore { startDate: LocalDate, endDate: LocalDate -> /* ... */ }
```

---

### 5. Interact with `WeekView`

You can attach various listeners to `WeekView`. The example code below highlights the most common ones. You find the full list of available listeners [here](https://github.com/thellmund/Android-Week-View/wiki/Listeners).

```kotlin
// Be notified whenever the user clicks on an event
weekView.setOnEventClickListener { calendarItem, eventRect -> /* ... */ }

// Be notified whenever the user long-clicks on an event
weekView.setOnEventLongClickListener { calendarItem, eventRect -> /* ... */ }

// Be notified whenever the user clicks on an area where no event is displayed
weekView.setOnEmptyViewClickListener { time -> /* ... */ }

// Be notified whenever the first and last visible date changes, for instance
// because the user scrolled horizontally
weekView.setOnRangeChangeListener { firstVisibleDate, lastVisibleDate -> /* ... */ }
```