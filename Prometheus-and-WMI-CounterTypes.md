## Prometheus and WMI CounterTypes
WMI performance counters hava many types, and those need to be mapped to Prometheus' types. Below is a listing of WMI types, the Prometheus type that should be used, and any processing that needs to be done.

This applies to WMI classes inheriting `Win32_PerfRawData`.

| WMI type                              | Prometheus type | Notes                                |
|---------------------------------------|-----------------|--------------------------------------|
| `PERF_COUNTER_RAWCOUNT_HEX`           | `gauge`         |                                      |
| `PERF_COUNTER_LARGE_RAWCOUNT_HEX`     | `gauge`         |                                      |
| `PERF_COUNTER_TEXT`                   |  ??             | A string                             |
| `PERF_COUNTER_RAWCOUNT`               | `gauge`         |                                      |
| `PERF_COUNTER_LARGE_RAWCOUNT`         | `gauge`         |                                      |
| `PERF_DOUBLE_RAW`                     |  ??             | No docs                              |
| `PERF_COUNTER_DELTA`                  | `gauge`         |                                      |
| `PERF_COUNTER_LARGE_DELTA`            | `gauge`         |                                      |
| `PERF_SAMPLE_COUNTER`                 | `counter`       |                                      |
| `PERF_COUNTER_QUEUELEN_TYPE`          | `gauge`         |                                      |
| `PERF_COUNTER_LARGE_QUEUELEN_TYPE`    | `gauge`         |                                      |
| `PERF_COUNTER_100NS_QUEUELEN_TYPE`    | `gauge`         |                                      |
| `PERF_COUNTER_OBJ_TIME_QUEUELEN_TYPE` | `gauge`         |                                      |
| `PERF_COUNTER_COUNTER`                | `counter`       |                                      |
| `PERF_COUNTER_BULK_COUNT`             | `counter`       |                                      |
| `PERF_RAW_FRACTION`                   | `gauge`         |                                      |
| `PERF_COUNTER_TIMER`                  | `counter`       | Units are "high-resolution performance counter"                                 |
| `PERF_PRECISION_SYSTEM_TIMER`         | `counter`       | Units are "system performance timer"                                     |
| `PERF_100NSEC_TIMER`                  | `counter`       | Normalize to seconds (`value / 1e7`)                                    |
| `PERF_PRECISION_100NS_TIMER`          | `counter`       | Normalize to seconds (`value / 1e7`) |
| `PERF_OBJ_TIME_TIMER`                 | `counter`       | Object-specific units                |
| `PERF_PRECISION_OBJECT_TIMER`         | `counter`       | Object-specific units                |
| `PERF_SAMPLE_FRACTION`                | 2x`gauge`       | Verify units                         |
| `PERF_COUNTER_TIMER_INV`              |                 |                                      |
| `PERF_100NSEC_TIMER_INV`              |                 |                                      |
| `PERF_COUNTER_MULTI_TIMER`            |                 |                                      |
| `PERF_100NSEC_MULTI_TIMER`            |                 |                                      |
| `PERF_COUNTER_MULTI_TIMER_INV`        |                 |                                      |
| `PERF_100NSEC_MULTI_TIMER_INV`        |                 |                                      |
| `PERF_AVERAGE_TIMER`                  |                 |                                      |
| `PERF_ELAPSED_TIME`                   |                 |                                      |
| `PERF_COUNTER_NODATA`                 |                 |                                      |
| `PERF_AVERAGE_BULK`                   |                 |                                      |
| `PERF_SAMPLE_BASE`                    |                 |                                      |
| `PERF_AVERAGE_BASE`                   |                 |                                      |
| `PERF_RAW_BASE`                       |                 |                                      |
| `PERF_PRECISION_TIMESTAMP`            |                 |                                      |
| `PERF_LARGE_RAW_BASE`                 |                 |                                      |
| `PERF_COUNTER_MULTI_BASE`             |                 |                                      |
| `PERF_COUNTER_HISTOGRAM_TYPE`         |                 |                                      |
