By using the **@RestEvents** annotation one can trigger multiple events at once.  
Simply list all **@RestEvent** that should be triggered when the REST API is invoked.

```java
@GET
@Path("/multi/{code}")
@RestEvents({
	@RestEvent(description = "React on 404!",
		processor = Test404Event.class, 
		response = 404
	),
	@RestEvent(description = "React on 404!",
		processor = Test400Event.class,  
		response = 400
	),
	@RestEvent(description = "React on 200",
		processor = Test200Event.class, 
		response = 200
	)
})
@Produces(MediaType.APPLICATION_JSON)
public Response setMultiStatus(@PathParam("code") int code) {
	return Response.ok("multi: " + code).status(code).build();
}
```