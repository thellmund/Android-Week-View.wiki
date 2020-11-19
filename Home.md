## Getting started with WeekView

Add the JitPack repository to your project-level `build.gradle` file.

```groovy
allprojects {
  repositories {
    // your other repositories ...
    maven { url 'https://jitpack.io' }
  }
}
```

WeekView requires at minimum Java 8 and Android API 15. Make sure you include the following in your module-level `build.gradle` file.

```groovy
android {
  // ...
  compileOptions {
    sourceCompatibility JavaVersion.VERSION_1_8
    targetCompatibility JavaVersion.VERSION_1_8
  }
  kotlinOptions {
    jvmTarget = "1.8"
  }
}
```

Then, add the dependency for WeekView to your module-level `build.gradle` file.

```groovy
implementation 'com.github.thellmund.Android-Week-View:core:5.1.0'
```

If you use [JodaTime](https://github.com/dlew/joda-time-android), the [Java 8 Date API (JSR310)](https://www.oracle.com/technetwork/articles/java/jf14-date-time-2125367.html) or [ThreeTenABP](https://github.com/JakeWharton/ThreeTenABP), you can add the following additional dependencies to use `LocalDate` and `LocalDateTime` instead of `Calendar`.

```groovy
implementation 'com.github.thellmund.Android-Week-View:jodatime:5.1.0'
implementation 'com.github.thellmund.Android-Week-View:jsr310:5.1.0'
implementation 'com.github.thellmund.Android-Week-View:threetenabp:5.1.0'
```

To allow emojis in the titles and subtitles of your events, add the following dependency. Then, call `weekView.enableEmojiProcessing()` before submitting events to WeekView.

```groovy
implementation 'com.github.thellmund.Android-Week-View:emoji:5.1.0'
```


## Usage

To use WeekView, perform the following steps: 
1. Add WeekView to your XML layout file
2. Make your data class implement `WeekViewDisplayable`
3. Provide data to WeekView
4. Interact with WeekView

Finally, I recommend to become familiar with the [WeekView nomenclature](https://github.com/thellmund/Android-Week-View/wiki/Nomenclature).

---

### 1. Add WeekView to your layout

You need to add WeekView in your XML layout file. You can customize the appearance [with these attributes](https://github.com/thellmund/Android-Week-View/wiki/Customization-Attributes). 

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
  app:headerPadding="12dp"
  app:columnGap="8dp"
  app:numberOfVisibleDays="3"
  app:headerBackgroundColor="@color/light_gray"
  app:dayBackgroundColor="@color/white"
  app:todayBackgroundColor="@color/light_blue" />
```

---

### 2. Make your data class implement `WeekViewDisplayable`

Imagine you have a data class `Event` that you want to display in WeekView. To do so, make it conform to `WeekViewDisplayable<Event>`. In `toWeekViewEvent()`, construct a `WeekViewEvent<T>` by using `WeekViewEvent.Style.Builder` and `WeekViewEvent.Builder`.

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
    // Build the styling of the event, for instance by adding 
    // a custom background color
    val style = WeekViewEvent.Style.Builder()
      .setBackgroundColor(color)
      .build()

    // Build the WeekViewEvent via the Builder
    return WeekViewEvent.Builder<Event>(data = this)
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

#### 3. Provide data to WeekView

To provide data to WeekView, you need to hook up WeekView with an adapter. `WeekView.SimpleAdapter` and `WeekView.PagingAdapter` are available out-of-the-box, but you can also create your own.

##### Simple Adapter

This adapter allows to submit a single list of elements to WeekView. Whenever you submit a new list, the previously submitted list will be removed.

```kotlin
class BasicActivity : AppCompatActivity() {
  private val viewModel by viewModels<BasicViewModel>()
  
  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_basic)
    
    val adapter = WeekView.SimpleAdapter<Event>()
    weekView.adapter = adapter
    
    viewModel.events.observe(this) { events ->
      adapter.submit(events)
    }
  }
}
```

##### Paging Adapter

This adapter allows to submit elements to WeekView in a paginated way. Previously submitted elements are cached. If the user scrolls to a date range that hasn’t been cached, a callback to `onLoadMore` will be dispatched.

```kotlin
class PagingActivity : AppCompatActivity() {
  private val apiService = MyApiService()
  
  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_basic)
    
    val adapter = MyCustomAdapter(loadMoreHandler = this::loadMore)
    weekView.adapter = adapter
  }
  
  private fun loadMore(startDate: Calendar, endDate: Calendar) {
    // Whenever WeekView requires a new date range to be loaded, we fetch this
    // information from our backend.
    apiService.fetch(startDate, endDate) { results ->
      adapter.submit(results)
    }
  }
}

class MyCustomAdapter(
  private val loadMoreHandler: (startDate: Calendar, endDate: Calendar) -> Unit
) : WeekView.PagingAdapter<Event>() {
  override fun onLoadMore(startDate: Calendar, endDate: Calendar) {
    loadMoreHandler(startDate, endDate)
  }
}
```

##### JodaTime, JSR310 and ThreeTenABP

If you use WeekView with [JodaTime](https://github.com/dlew/joda-time-android), the [Java 8 Date API (JSR310)](https://www.oracle.com/technetwork/articles/java/jf14-date-time-2125367.html) or [ThreeTenABP](https://github.com/JakeWharton/ThreeTenABP), you can use custom adapters instead of `WeekView.SimpleAdapter<T>` and `WeekView.PagingAdapter<T>`.

- **JodaTime**: Use `WeekViewSimpleAdapterJodaTime<T>` and `WeekViewPagingAdapterJodaTime<T>`.
- **JSR310**: Use `WeekViewSimpleAdapterJsr310<T>` and `WeekViewPagingAdapterJsr310<T>`.
- **ThreeTenABP**: Use `WeekViewSimpleAdapterThreeTenAbp<T>` and `WeekViewPagingAdapterThreeTenAbp<T>`.

---

### 4. Interact with WeekView

You can enable interaction with WeekView by extending each adapter and overriding any of the following methods: 

```kotlin
class MyCustomAdapter : WeekView.SimpleAdapter<T>() {
  fun onEventClick(data: T)
  fun onEventClick(data: T, bounds: RectF)
  fun onEventLongClick(data: T)
  fun onEventLongClick(data: T, bounds: RectF)
  fun onEmptyViewClick(time: Calendar)
  fun onEmptyViewLongClick(time: Calendar)
  fun onRangeChanged(firstVisibleDate: Calendar, lastVisibleDate: Calendar)
}
```
