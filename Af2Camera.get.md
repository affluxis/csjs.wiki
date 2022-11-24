**Usage**  
`Af2Camera.get([index])`

**Parameters**  
`index` - An optional zero-based integer that specifies which camera to get, as determined from the array returned by `Af2Camera.names`. To get the default camera (which is recommended for most applications), omit this parameter.

**Returns**  
If `index` is not specified, this method returns a reference to the default camera. If no cameras are available or installed, the method returns `undefined`. If `index` is specified, this method returns a reference to the requested camera, or `undefined` if it is not available.

**Description**  
Method; returns a reference to a Af2Camera object for capturing video. To actually begin capturing the video, you must attach the Af2Camera object either to a Af2Video object (see Af2Video.attachVideo) or to a NetStream object (see NetStream.attachVideo). (The NetStream object is available only with Flash Communication Server.)

Method; accepts the connection call from a client to the server. The `Af2Application.onConnect` event handler is invoked on the server side to notify a script when `Af2NetConnection.connect` is called from the client side. You can use the `Af2Application.acceptConnection` method inside an `Af2Application.onConnect` event handler to accept a connection from a client. You can use the `Af2Application.acceptConnection` method outside an `Af2Application.onConnect` event handler to accept a client connection that had been placed in a pending state (for example, to verify a user name and password).

**Example**  
The following example uses the `Af2Application.acceptConnection` method to accept the connection from client1:

`Af2Application.onConnect = function(client1) {`  
  `// insert code here`  
  `Af2Application.acceptConnection(client1);`  
  `client1.call('welcome');`  
`};`

**See also**  
[Af2Application.onConnect](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.onConnect), [Af2Application.rejectConnection](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.rejectConnection)