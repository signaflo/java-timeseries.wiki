At the heart of the *Java Time Series* library is the timeseries package. Time series are mappings from observation _times_ to observation _values_. In the TimeSeries class, each observation time is represented as an [OffsetDateTime](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html) from Java 8's time API, and each observation value is represented as a primitive double. 

### Creating a time series
The bare minimum needed to create a new time series is an array of primitive doubles. For example, the simplest way of creating a new time series is the following: `TimeSeries series = TimeSeries.from(1, 2, 3)`.

The arrayFrom static methods in the DoubleFunctions utility class can help if the data is instead stored as either an array or [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) of some subtype of [Number](https://docs.oracle.com/javase/8/docs/api/java/lang/Number.html). Supplying such data as the argument to the arrayFrom method will return an array of primitive doubles which can in turn be used to construct a new TimeSeries object.

```java
import static data.DoubleFunctions.arrayFrom;

Collection<Integer> c = Arrays.asList(1, 2, 3);
double[] data = arrayFrom(c);
TimeSeries series = TimeSeries.from(data);
```