## Intro

java-timeseries is a pure java library enabling modeling and analysis of fixed interval, possibly periodic, time series.

## Future Development

The core focus areas of development in the near future will be the following:

* Transition to Reactive Streaming infrastructure. Check out the aptly named 'streaming' branch for an idea of what's to come. The idea is to utilize the [RxJava](https://github.com/ReactiveX/RxJava/wiki) library internally while publicly exposing an interface based on the [Java 9 Flow](https://docs.oracle.com/javase/9/docs/api/java/util/concurrent/Flow.html) API. This change will allow us to model a time series as an infinite stream. This will also allow clients to observe and automatically react to dynamic updates of time series objects. The desired functionality that is driving this change is to have one or more ARIMA models observe the same time series while updating the model fit and future predictions without any extra work on the part of the programmer. 