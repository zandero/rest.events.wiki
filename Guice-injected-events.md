# Guice injection in events

Events that are dependent on an Guice injected class must be registered:

```java
RestFilterModule.addRestEvent(binder(), SimpleGuiceEvent.class);
```

Once the event is registered we can initialize it with an **@Inject** constructor:
```java
public class SimpleGuiceEvent implements RestEventProcessor {

	private final TestService service;

	@Inject
	public SimpleGuiceEvent(TestService testService) { // test service is provided by Guice
		service = testService;
	}

	@Override
	public RestEventResult execute(Serializable entity, RestEventContext context) throws Exception {

		int result = service.add(10, 20);
		BaseRestTest.setEvent("simple_guice_event: " + result, entity, context);

		return RestEventResult.ok();
	}
}
```