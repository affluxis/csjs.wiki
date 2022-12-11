The Af2NetConnection, Af2NetStream, and Af2SharedObject objects provide an onStatus/onSync/onResult event handlers that use an information object for providing information, status, or error messages. To respond to this event handler, you must create a function to process the information object, and you must know the format and contents of the information object returned.

**Af2NetConnection information objects**  
`Af2NetConnection.Connect.Closed`, status, The connection was successfully closed.  
`Af2NetConnection.Connect.InvalidApp`, error, The application name specified during the connection attempt was not found on the server.  
`NetConnection.Connect.Rejected`, error, The client does not have permission to connect to the application, or the application expected different parameters from those that were passed, or the application specifically rejected the client. This information object also has an `application` property, which contains the value returned by the `Af2Application.rejectConnection` server-side method.  
`Af2NetConnection.Connect.Success`, status, The connection attempt succeeded.

**Af2NetStream information objects**  
`Af2NetConnection.Connect.Closed`, status, The connection was successfully closed.  