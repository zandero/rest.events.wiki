### Bind event to a specific response code
Event can be triggered only on a specific response code.  
For instance the following **Test404Event** is only triggered when the status code is **404** 

```java
@GET
@Path("/status/{code}")
@RestEvent(description = "React on 404!",
	processor = Test404Event.class, // trigger 404 event
	response = 404
)
@Produces(MediaType.APPLICATION_JSON)
public Response setStatus(@PathParam("code") int code) {
	return Response.ok("status: " + code).status(code).build();
}
```
