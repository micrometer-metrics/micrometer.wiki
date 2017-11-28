## Histograms and Quantiles

The entire histogram/quantile API has been replaced by an implementation built on [HdrHistogram](https://github.com/HdrHistogram/HdrHistogram). Support for non-numeric histograms, non-cumulative histograms, and manual bucket selection were removed. Published quantiles now emanate from `HdrHistogram`, so references to the four alternative quantile algorithms that existed in 1.0.0-rc.2 and earlier have also been removed. The new support looks like this from the perspective of a timer builder:

```java
Timer.builder("my.timer")
   .publishPercentiles(0.5, 0.95) // median and 95th percentile
   .publishPercentileHistogram()
   .sla(Duration.ofMillis(100))
   .minimumExpectedValue(Duration.ofMillis(1))
   .maximumExpectedValue(Duration.ofSeconds(10))
```

* `publishPercentiles` - This is used to publish percentile values computed in your app. These values are non-aggregable across dimensions.
* `publishPercentileHistogram` - This is used to publish a histogram suitable for computing aggregable (across dimension) percentile approximations in Prometheus using `histogram_quantile` and Atlas using `:percentile`. The buckets in the resulting histogram are preset by Micrometer based on a generator that has been determined empirically by Netflix to yield a reasonable error bound on most real world timers and distribution summaries. The generator yields 276 buckets by default, but Micrometer only ships those that are within the range set by `minimumExpectedValue` and `maximumExpectedValue`, inclusive. Micrometer clamps timers by default to a range of 1 millisecond to 1 minute, yielding 73 histogram buckets per timer dimension. `publishPercentilesHistogram` has no effect on systems that do not support aggregable percentile approximations -- no histogram is shipped for these systems.
* `sla` - Publish a cumulative histogram with buckets defined by your SLAs. Used in concert with `publishPercentileHistogram` on a monitoring system that supports aggregable percentiles, this setting _adds_ additional buckets to the published histogram. Used on a system that does not support aggregable percentiles, this setting causes a histogram to be published with _only_ these buckets.
* `minimumExpectedValue`/`maximumExpectedValue` - Controls the number of buckets shipped by `publishPercentileHistogram` as well as controlling the accuracy and memory footprint of the underlying `HdrHistogram` structure.

### The `@Timed` annotation

* `@Timed(percentiles = {0.5, 0.95})` is now tied to `publishPercentiles`.
* `@Timed(histogram = true)` is now tied to `publishPercentileHistogram`.

### Time windowing of histogram/quantile values

Micrometer contains a ring-buffer of `HdrHistogram` data structures to implement a time-window approach to decaying values used to compute percentiles and histogram bucket values. Two properties control the behavior of the ring buffer:

* `maxAge` - The total time that values are recorded to any one histogram in the ring buffer before the histogram is reset and the buffer rotated.
* `ageBuckets` - The number of histograms in the ring buffer.

NOTE: The current head of the master branch does not expose these properties as part of the public API for configuration. This must change before 1.0.0-rc.3.

### Meter Filters

A new filter mechanism has been introduced to allow you to exercise greater control over how and when meters are registered. Some use cases this covers:

1. Replacing tag values contribute to a high-cardinality dimension with a substitute to lower the cardinality.
2. Ignoring certain tags entirely.
3. Preventing meters from being registered (instead returning a NOOP equivalent).
4. Anything else you want to do to affect the meter's ID.

```
registry.config()
   .meterFilter(MeterFilter.replaceTagValues("status", s -> s.charAt(0) + "xx", "200"));
   .meterFilter(MeterFilter.ignoreTags("expensive"))
   .meterFilter(MeterFilter.deny(id -> "bytes".equals(id.getBaseUnit())) // contrived, i know
   .meterFilter(MeterFilter.denyNameStartsWith("jvm"));
```

### Configuration of Clamps, etc Across the App

`timerPercentilesMax` and `timerPercentilesMin` have been removed on all registry configuration interfaces. The goal is to replace coarse configuration properties like these with a property driven approach that will look something like this (the full feature will be delivered in 1.0.0-rc.4):

```yml
spring.metrics.filter.my.timer:
    percentiles: 0.95,0.99
    percentileHistogram: true
    enabled: false
    maximumExpectedValue: 10s
    minimumExpectedValue: 10ms
    sla: 100ms, 1s
```

This mechanism needs to be sufficiently general to allow for any property-injection mechanism but shipping with a Spring-specific environment binding that looks like Boot's existing log filtering feature. For the Spring-specific binding, the idea is to allow you to configure a whole set of meters through wildcarding:

```yml
spring.metrics.meter.http.*:
   percentiles: 0.95 # turn on 95th percentile calculation for all "http"-prefixed timers
```

## Datadog Metrics Structure

1.0.0-rc.3 changes the format of the metrics published to Datadog by the direct-to-API `DatadogMeterRegistry` to match the format of the metrics published by `dogstatsd`. The goal is to allow you to use `DatadogMeterRegistry` and `StatsdMeterRegistry` (with a `Datadog` flavor) interchangeably. The new format is also easier to handle in Datadog's UI, with values like timer values precalculated by Micrometer.

A Micrometer timer will now emit metrics like this in Datadog (all values now in milliseconds rather than nanoseconds):
* `my.timer.sum` - total time over the last step interval
* `my.timer.count`
* `my.timer.avg`
* `my.timer.max`
* `my.timer.95percentile`, `my.timer.50percentile`, etc. - Driven by a timer's `publishPercentiles` selection (or `@Timed(percentiles = ..)`).

Unlike dogstatsd, Micrometer does not calculate and publish standard deviation. Almost all real world timers are strongly multimodal, so standard deviation is not a useful measure.

## Influx Metrics Structure

(Paralleling the work on Datadog)

1.0.0-rc.3 changes the format of the metrics published to Influx by the direct-to-database `InfluxMeterRegistry` to match the format of the metrics published by `Telegraf`. The goal is to allow you to use `InfluxMeterRegistry` and `StatsdMeterRegistry` (with a `Telegraf` flavor) interchangeably. The new format is also easier to query in Influx, with values like timer values precalculated by Micrometer.

A Micrometer timer will now emit metrics like this in Influx (all values now in milliseconds rather than nanoseconds):

![](https://image.ibb.co/fW7OdG/image.png)

Unlike Telegraf, Micrometer does not calculate and publish standard deviation. Almost all real world timers are strongly multimodal, so standard deviation is not a useful measure.

## Changes to `MeterRegistry` API

* Both `createId` methods have been removed.
* All signatures like `counter(Meter.Id id)` have been removed, as it is preferable to use the fluent builders on each type like `Counter.builder(..)` for this purpose.
* `MeterRegistry` is no longer an interface, having been consolidated with `AbstractMeterRegistry` (which no longer exists). This was necessary to give the fluent builders on each metric type a package private meter-creating method that wouldn't be exposed to the end user.

## Addition of Fluent Builders for Additional Meter Types

Fluent builders were added for `FunctionTimer`, `FunctionCounter`, and `TimeGauge`.