The Af2NetConnection, Af2NetStream, and Af2SharedObject objects provide an onStatus/onSync/onResult event handlers that use an information object for providing information, status, or error messages. To respond to this event handler, you must create a function to process the information object, and you must know the format and contents of the information object returned.

**Af2NetConnection information objects**  
`Af2NetConnection.Connect.Closed`, status, The connection was successfully closed.
NetConnection.Connect.InvalidApp, error, The application name specified during the connection attempt was not found on the server.