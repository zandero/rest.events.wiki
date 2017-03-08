Events that are dependent on an Guice injected class must be registered (via multibinding):

## Simple way 
Use the helper method to add all your "Guice" events

```java
RestFilterModule.addRestEvent(binder(), SimpleGuiceEvent.class);
```

## Custom way
Alternatively you can roll your own Multibinder to bind all Guice events

```java
Multibinder eventProcessors = Multibinder.newSetBinder(binder, RestEventProcessor.class); 
eventProcessors.addBinding().to(SimpleGuiceEvent.class);
eventProcessors.addBinding().to(processor_2);
..
eventProcessors.addBinding().to(processor_N);
```

## Guice event example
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