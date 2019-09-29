`WeekView` offers extensions for [JodaTime](https://github.com/dlew/joda-time-android), the [Java 8 Date API (JSR310)](https://www.oracle.com/technetwork/articles/java/jf14-date-time-2125367.html) and [ThreeTenABP](https://github.com/JakeWharton/ThreeTenABP). When added to your module-level `build.gradle` file, properties and methods that would normally use `Calendar` will use the appropriate type from these libraries, such as `LocalDate` and `LocalDateTime`. 

**Note**: Overloading properties is not possible. Therefore, the following properties are not available on `WeekView` directly, but on `WeekView.adapter`: 
- `firstDayOfWeek: Int`
- `minDate: LocalDate?`
- `maxDate: LocalDate?`
- `firstVisibleDate: LocalDate?`
- `lastVisibleDate: LocalDate?`

### JodaTime
To use `WeekView` with [JodaTime](https://github.com/dlew/joda-time-android), add the following dependency to your module-level `build.gradle` file. 

```groovy
implementation 'com.github.thellmund.Android-Week-View:jodatime:4.0.0'
```

### Java 8 Date API (JSR310)
To use `WeekView` with the [Java 8 Date API (JSR310)](https://www.oracle.com/technetwork/articles/java/jf14-date-time-2125367.html), add the following dependency to your module-level `build.gradle` file. 

```groovy
implementation 'com.github.thellmund.Android-Week-View:jsr310:4.0.0'
```

### ThreeTenABP
To use `WeekView` with [ThreeTenABP](https://github.com/JakeWharton/ThreeTenABP), add the following dependency to your module-level `build.gradle` file. 

```groovy
implementation 'com.github.thellmund.Android-Week-View:threetenabp:4.0.0'
```
