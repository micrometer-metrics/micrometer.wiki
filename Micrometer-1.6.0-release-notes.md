1.6.x is an LTS release line - see the [support page](https://micrometer.io/docs/support) for more information on LTS vs non-LTS releases. This release contains changes from the [1.6.0 milestone](https://github.com/micrometer-metrics/micrometer/milestone/71?closed=1).

Thank you to all the people who contributed to this release.

---

## Compatibility impacting
* `[ElasticMeterRegistry]` https://github.com/micrometer-metrics/micrometer/pull/2288 Default index name prefix has been changed from `metrics` to `micrometer-metrics` to avoid a conflict with a built-in index template for an xpack feature in Elasticsearch 7.9
* `Kafka` metrics - https://github.com/micrometer-metrics/micrometer/issues/2256 The tag for client id on Kafka metrics has been changed from `client-id` to `client.id` to match the previous version of Kafka metrics from `KafkaConsumerMetrics` and to follow our canonical format. Likewise `kafka-version` has been updated to `kafka.version`. A `MeterFilter` can be applied to undo the tag name change or to apply this change to 1.5.x versions of Micrometer. For example:
Users who want `client.id` in 1.5.x should configure `MeterFilter.renameTag("kafka", "client-id", "client.id")`
Users who want `client-id` in 1.6.x should configure the opposite filter: `MeterFilter.renameTag("kafka", "client.id", "client-id")`.
* `[GraphiteMeterRegistry]` https://github.com/micrometer-metrics/micrometer/pull/2083 Graphite tags should work out of the box now but requires the `metrics-graphite` dependency version 4.1.8 or later
* `[GraphiteMeterRegistry]` https://github.com/micrometer-metrics/micrometer/issues/2164 In order to retain the final publish on close behavior, users should be using at least version 4.1.8 of the `metrics-core` dependency.
* `[WavefrontMeterRegistry]` https://github.com/micrometer-metrics/micrometer/issues/2175 `wavefront-sdk-java` 2.4 or later is required now.

## New Meter Registries
* HealthMeterRegistry for SLO-based health indicators. See https://github.com/micrometer-metrics/micrometer/issues/2055

## New metrics
* https://github.com/micrometer-metrics/micrometer/issues/1875 Metrics for OkHttp ConnectionPool
* https://github.com/micrometer-metrics/micrometer/pull/1712 CommonsObjectPool2Metrics
* https://github.com/micrometer-metrics/micrometer/issues/2097 Expose per-region statistics for Hibernate L2 cache
* https://github.com/micrometer-metrics/micrometer/pull/2248 Tomcat connection metrics
* https://github.com/micrometer-metrics/micrometer/pull/2199 Add counters for QueryPlanCacheHit and QueryPlanCacheMiss in HibernateMetrics

## Enhancements
* https://github.com/micrometer-metrics/micrometer/issues/1861 Support Shenandoah GC in JvmGcMetrics
* https://github.com/micrometer-metrics/micrometer/issues/2305 Support ZGC in JvmGcMetrics
* https://github.com/micrometer-metrics/micrometer/pull/2185 Add option to disable illegal access in ExecutorServiceMetrics
* https://github.com/micrometer-metrics/micrometer/issues/2068 Add onMeterRegistrationFailed listener configuration to MeterRegistry

## Registry-specific changes
### CloudWatch
* https://github.com/micrometer-metrics/micrometer/issues/2088 Support of high resolution metrics for CloudWatch
### Elasticsearch
* https://github.com/micrometer-metrics/micrometer/issues/2255 Default index pattern changed for compatibility with Elasticsearch 7.9 xpack metrics index template
### Wavefront
* https://github.com/micrometer-metrics/micrometer/issues/2175 Allow step intervals at finer than whole second granularity for Wavefront