# Event example

Prerequisites:
* events must implement the `RestEventProcessor` interface
* event must have a empty public constructor (if not Guice enabled)


```java
@GET
@Path("/ping")
**@RestEvent(processor = PingEvent.class)**
@Produces(MediaType.APPLICATION_JSON)
public String ping() {

    return "ping";
}
```

```java
public class PingEvent implements RestEventProcessor {
    @Override
    public RestEventResult execute(Serializable entity, RestEventContext context) throws Exception {
        // magic happens here
        return RestEventResult.ok();
    }
}
```