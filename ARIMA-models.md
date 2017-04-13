*Java Time Series* is one of the few open source time series libraries that supports seasonal ARIMA modeling.

There are a minimum of three steps required to fit an ARIMA model, whether seasonal or non-seasonal.
1. Build a time series (timeseries.TimeSeries) object with your data.
2. Specify the model order (`timeseries.models.arima.Arima.ModelOrder`). This can be conveniently done using the `Arima.order()` static factory constructors.
3. Build an `Arima` object, which implements the Model (`timeseries.models.Model`) interface, with the time series and the model order from the first two steps.

For an example, we'll use [debit cards](https://cran.r-project.org/web/packages/fpp/), a monthly series made available by Rob Hyndman, which can be loaded by calling `data.TestData.debitcards()`.

First, import the classes we discussed above.

```java
import data.TestData;
import timeseries.TimeSeries;
import timeseries.models.Model;
import timeseries.models.arima.Arima;
```

Next, we follow step one and create the series.

```java
TimeSeries timeSeries = TestData.debitcards();
```

For step two, we can specify any model order that we think is reasonable. Let's use what is referred to as the *airline model* from Box & Jenkins.

```java
Arima.ModelOrder modelOrder = Arima.order(0, 1, 1, 0, 1, 1); # Note that intercept fitting will automatically be turned off
```

Finally, for step three, we again use a static factory constructor to create the Arima model.

```java
Model model = Arima.model(timeSeries, modelOrder);
```

Once we have our model, there are lots of useful methods we can call on it to extract information.
