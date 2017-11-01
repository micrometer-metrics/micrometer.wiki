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

### Time windowing of histogram/quantile values

Micrometer contains a ring-buffer of `HdrHistogram` data structures to implement a time-window approach to decaying values used to compute percentiles and histogram bucket values. Two properties control the behavior of the ring buffer:

* `maxAge` - The total time that values are recorded to any one histogram in the ring buffer before the histogram is reset and the buffer rotated.
* `ageBuckets` - The number of histograms in the ring buffer.

NOTE: The current head of the master branch does not expose these properties as part of the public API for configuration. This must change before 1.0.0-rc.3.

