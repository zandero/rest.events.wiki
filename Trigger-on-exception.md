Events can be triggered in case an exception is thrown while the REST API is processing the request.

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