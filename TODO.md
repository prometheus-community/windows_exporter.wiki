## TODO

If you are working on a task, please put your github @name next to it 

  * ~~improve naming in perf.go in accordance with https://prometheus.io/docs/instrumenting/writing_exporters/#naming~~
  * ~~perf: export all disks ... currently only first disk is exported~~
  * ~~use help text to indicate underlying WMI metrics, rather than human-readable text~~
  * ~~perf: hardcode the "_Total" disk and always exclude it~~
  * ~~perf: FreeMegabytes should be a ratio~~
  * ~~perf: dont export Avg* and *_Base values (https://github.com/martinlindhe/wmi_exporter/issues/4)~~

## Roadmap
  * stabilize naming
  * large scale testing