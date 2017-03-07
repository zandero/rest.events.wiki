By default all events are executed asynchronously (in case a thread pool is provided).

This enables speedy execution of REST calls and offloads the longer lasting actions.    
One must not forget that **excessive call to a certain REST can fill up the thread pool!**

In order to execute events asynchronously a thread pool must be provided to the `RestEventFilter`,
this is best done by either:
* binding the AsyncRestFilterModule in your project
* or providing you own thread pool implementation by implementing and binding a `RestEventThreadPool`

```java
@RestEvent(description = "React on 404!",
	processor = Test404Event.class,
	response = HttpStatus.NOT_FOUND_404,
	async = true // DEFAULT
)
```

We can also manually disable asynchronous event execution with **async = false** annotation parameter

```java
@RestEvent(description = "React on 404!",
	processor = Test404Event.class, // trigger 404 event
	response = HttpStatus.NOT_FOUND_404,
	async = false
)
```

 