**Usage**  
`Af2Camera.get([index])`

**Parameters**  
`index` - An optional zero-based integer that specifies which camera to get, as determined from the array returned by `Af2Camera.names`. To get the default camera (which is recommended for most applications), omit this parameter.

**Returns**  
If `index` is not specified, this method returns a reference to the default camera. If no cameras are available or installed, the method returns `undefined`. If `index` is specified, this method returns a reference to the requested camera, or `undefined` if it is not available.

**Description**  
Method; returns a reference to a Af2Camera object for capturing video. To actually begin capturing the video, you must attach the Af2Camera object either to a Af2Video object or to a Af2NetStream object. Unlike objects that you create using the new constructor, multiple calls to `Af2Camera.get` reference the same camera. Thus, if your script contains the lines `cam1 = Af2Camera.get()` and `cam2 = Af2Camera.get()`, both `cam1` and `cam2` reference the same (default) camera. In general, you shouldn’t pass a value for `index`; simply use `Af2Camera.get()` to return a reference to the default camera. When a client runtime tries to access the camera returned by `Af2Camera.get` — for example, when you issue `Af2NetStream.attachVideo` or `Video.attachVideo` — the target environment displays a Privacy dialog box that lets the user choose whether to allow or deny access to the camera. You can display the Privacy panel for the user by using `System.showSettings(0)`. To determine whether any cameras are installed, use `Af2Camera.names.length`. To display the target environment Camera Settings panel, which lets the user choose the camera to be referenced by `Af2Camera.get`, use `Af2System.showSettings(3)`.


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