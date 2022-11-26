**Usage**  
`myConnection.onResult = function(infoObject) {`  
  `// Your code here`  
`}`

**Parameters**  
`infoObject` - A parameter defined according to the result.

**Description**  
Event handler; invoked when a server responds with a message.

**Example**  
The following example writes data about the result of a server-to-client (return) call.

`reconnection.onResult = function(info) {`  
  `log += 'Application status.\n';`  
  `log += 'Method: ' + info.method + '\n';`  
  `log += 'Application: ' + info.application + '\n';`  
`}`

**See also**  
[Af2Application.onConnect](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.onConnect), [Af2Application.rejectConnection](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.rejectConnection)
