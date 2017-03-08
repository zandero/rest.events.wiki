# RestEvents for RestEasy

This is a small library that enables triggering of additional events to be executed when a RestEasy REST API is called. It is intended to be used in combination with Guice dependency injection.

It supports:
* synchronous and asynchronous event execution
* Guice injected events 
* triggering on specific HTTP response codes
* triggering on exceptions

Execution of events takes place in the moment the REST call is completed, the event itself receives the response entity and response HTTP code when invoked. 

> **NOTE:** If a REST API is excessively called the event triggering can fill up the underlying thread pool.  
> One should consider where events are appropriate, especially on publicly available REST API's.  
> An attack on a certain API with a RestEvent can **significantly impact** the REST performance.

## Setup
```xml
<dependency>      
      <groupId>com.zandero</groupId>      
      <artifactId>rest</artifactId>      
      <version>1.0</version>      
</dependency>
```

### Modules / Binding
Either bind **AsyncRestFilterModule** or manually bind following:

```java
bind(RestExceptionMapper.class); // mandatory for exception event filtering
bind(RestRequestEventFilter.class); // optional in case request duration log should be added
bind(RestResponseEventFilter.class); // mandatory for event filtering
bind(RestEventThreadPool.class).to(RestEventThreadPoolImpl.class); // optional for asynchronous event execution, one can bind his own thread pool if desired
```

## See also
* [Simple event example](Simple-event-example)
* [Bind event to response code](Trigger-on-specific-response)
* [Multiple event execution](Trigger-multiple-events)
* [Trigger on exception](Trigger-on-exception)
* [Utilizing the response entity](Event-and-response-entity)
* [Synchronous / asynchronous event execution](Synchronous asynchronous event execution)
* [Guice injected events](Guice injected events)

