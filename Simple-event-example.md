## Prerequisites:
* events must implement the `RestEventProcessor` interface
* event must have a empty public constructor (if not Guice enabled)

Events are bound to the REST API with the `@RestEvent` annotation.  
If no response code is defined the event will be triggered **on every** request to the given REST API.

### Bind the event to the REST API
```java
@GET
@Path("/ping")
@RestEvent(processor = PingEvent.class)
@Produces(MediaType.APPLICATION_JSON)
public String ping() {

    return "ping";
}
```

### Implement the event
The event must implement the `RestEventProcessor` interface **execute** method.  
The **execute** method provides two parameters:
* entity - the entity the REST API produced (the response)
* context - additional REST request information (query string parameters ...)

```java
public class PingEvent implements RestEventProcessor {
    @Override
    public RestEventResult execute(Serializable entity, RestEventContext context) throws Exception {
        // magic happens here
        return RestEventResult.ok();
    }
}
```

The rest event processor should return an **ok** or **fail** response.

