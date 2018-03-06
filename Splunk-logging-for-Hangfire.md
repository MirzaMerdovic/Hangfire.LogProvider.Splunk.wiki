# Introduction

Implementation of `Hangfire.Logging.ILogProvider` which enables forwarding of Hangfire logs to Splunk

# Requirements

1. Splunk up and running
2. Splunk - Http Event Collector enabled and configured

# TODOs

* Remove disposing of HttpClient it is a singelton, so I will leave ti to GC because disposing it is much troublesom
* Load tests 