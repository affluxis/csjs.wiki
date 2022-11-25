**Usage**  
`Af2Microphone.get([index])`

**Parameters**  
`index` - An optional zero-based integer that specifies which microphone to get, as determined from the array returned by `Af2Microphone.names`. To get the default microphone (which is recommended for most applications), omit this parameter.

**Returns**  
If `index` is not specified, this method returns a reference to the default microphone or, if it is not available, to the first available microphone. If no microphones are available or installed, the method returns `undefined`. If `index` is specified, this method returns a reference to the requested microphone, or `undefined` if it is not available.

**Description**  
Method; returns a reference to a Af2Microphone object for capturing audio. To actually begin capturing the audio, you must attach the Af2Microphone object to a Af2NetStream object. The Af2NetStream object is available only with the server. Unlike objects that you create using the `new` constructor, multiple calls to `Af2Microphone.get` reference the same microphone. Thus, if your script contains the lines
`mic1 = Af2Microphone.get()` and `mic2 = Af2Microphone.get()`, both `mic1` and `mic2` reference the same (default) microphone. In general, you shouldn’t pass a value for `index`; simply use `Af2Microphone.get()` to return a reference to the default microphone. You might use `index` in rare cases—for example, if your application is capturing audio from two microphones at the same time (applicable to desktop-only scenarios). When a client tries to access the microphone returned by `Af2Microphone.get` — for example, when you issue `Af2NetStream.attachAudio` the system displays a Privacy dialog box that lets the user choose whether to allow or deny access to the microphone. If `Af2Microphone.get` returns `undefined`, either the microphone is in use by another application, or there are no microphones installed on the system. To determine whether any microphones are installed, use `Af2Microphones.names.length`. To display the Af2Microphone Settings panel, which lets the user choose the microphone to be referenced by `Af2Microphone.get`, use `Af2System.showSettings(2)`.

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
