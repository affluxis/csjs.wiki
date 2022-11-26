**Usage**  
`myConnection.isConnected`

**Description**  
Read-only property; a Boolean value indicating whether the client is connected to the server (`true`) or not (`false`) through the specified connection. Whenever a connection is made or closed, this property is set.

**Example**  
The following example is attached to a toggle push button. When the user clicks the button, if the user is connected to the server, the connection is closed. If the user is not connected, a connection is established.

`function onCLick() {`  
  `if(connection.isConnected === true) {`  
    `connection.close(); `  
  `} else {`  
    `connection.connect(myURI);`  
  `}`  
`}`

**See also**  
[Af2Application.onConnect](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.onConnect), [Af2Application.rejectConnection](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.rejectConnection)
