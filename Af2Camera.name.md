**Usage**  
`activeCamera.name`

**Description**  
Read-only property; a string that specifies the name of the current camera, as returned by the camera hardware.

**Example**  
The following example displays the name of the default camera in the Console window.

`myCam = Af2Camera.get();`  
`trace('The camera name is: ' + myCam.name);`

**See also**  
[Af2Application.onConnect](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.onConnect), [Af2Application.rejectConnection](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.rejectConnection)
