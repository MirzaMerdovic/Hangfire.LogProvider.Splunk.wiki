# Introduction

Implementation of `Hangfire.Logging.ILogProvider` which enables forwarding of Hangfire logs to Splunk.

This is a more a POC than a logger that one should use in production because I didn't implement any sort of batch sending of messages (like sink) and if you are sending large quantities of messages that will equal to large quantities of http post request, but if you need something that has no external dependencies and you for example need to send only error messages this might come in handy.

# Requirements

1. Splunk up and running
2. Splunk - Http Event Collector enabled and configured

# TODOs

* Remove disposing of HttpClient it is a singelton, so I will leave ti to GC because disposing it is much troublesom
* Load tests 