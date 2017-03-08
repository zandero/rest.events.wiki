Events can be triggered in case an exception is thrown while the REST API is processing the request.

## Trigger on specific exception
```java
@GET
@Path("/exception_type/{code}")
@RestEvent(description = "Illegal argument exception",
	processor = TestExceptionEvent.class,
	exception = IllegalArgumentException.class
)	
@Produces(MediaType.APPLICATION_JSON)
public Response throwException(@PathParam("code") int code) throws RestException {
	throw new IllegalArgumentException("Given code is invalid");
}
```

## Trigger on exception with status code
Additionally we can listen to exceptions in combination with response code.  
Both conditions must be met (response code and exception) in order to trigger event.
```java
@GET
@Path("/exception_type/{code}")
@RestEvent(description = "Illegal argument exception",
	processor = TestExceptionEvent.class,
	exception = IllegalArgumentException.class,
        response = 406 
)	
@Produces(MediaType.APPLICATION_JSON)
public Response throwException(@PathParam("code") int code) throws RestException {
	throw new IllegalArgumentException("Given code is invalid");
}
```

## Create your custom exceptions
By default all exceptions are wrapped in `RestException` class and the output JSON looks like this:
```json
{
 "code":406,
 "message":"Illegal argument!"
}
```

To provide your custom exception JSON one can simply extend the `RestException` and provide additional fields.

### Custom REST exception example
```java
public class RestException400 extends RestException {

	private String info;

	public RestException400() {

		super(400, "This is a bad request!");
		info = "Some additional data";
	}

	@JsonProperty("info")
	public String getInfo() {

		return info;
	}
}
```

When throwing this exception the output JSON will look like:
```json
{
 "code":400,
 "message":"This is a bad request!",
 "info": "Some additional data"
}
```
