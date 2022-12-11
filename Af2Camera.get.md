**Usage**  
`Af2Camera.get([index])`

**Parameters**  
`index` - An optional zero-based integer that specifies which camera to get, as determined from the array returned by `Af2Camera.names`. To get the default camera (which is recommended for most applications), omit this parameter.

**Returns**  
If `index` is not specified, this method returns a reference to the default camera. If no cameras are available or installed, the method returns `undefined`. If `index` is specified, this method returns a reference to the requested camera, or `undefined` if it is not available.

**Description**  
Method; returns a reference to a Af2Camera object for capturing video. To actually begin capturing the video, you must attach the Af2Camera object either to a Af2Video object or to a Af2NetStream object. Unlike objects that you create using the new constructor, multiple calls to `Af2Camera.get` reference the same camera. Thus, if your script contains the lines `cam1 = Af2Camera.get()` and `cam2 = Af2Camera.get()`, both `cam1` and `cam2` reference the same (default) camera. In general, you shouldn’t pass a value for `index`; simply use `Af2Camera.get()` to return a reference to the default camera. When a client runtime tries to access the camera returned by `Af2Camera.get` — for example, when you issue `Af2NetStream.attachVideo` or `Video.attachVideo` — the target environment displays a Privacy dialog box that lets the user choose whether to allow or deny access to the camera. You can display the Privacy panel for the user by using `System.showSettings(0)`. To determine whether any cameras are installed, use `Af2Camera.names.length`. To display the target environment Camera Settings panel, which lets the user choose the camera to be referenced by `Af2Camera.get`, use `Af2System.showSettings(3)`. Note that scanning the hardware for cameras takes time.

**Note**  
Due to platform limitations, only a single instance of Af2Video with Af2Camera may be used on a non-desktop device.

**Example**  
The following example captures and displays video locally within a `Af2Video` object named `myVid`.

`myCam = Af2Camera.get();`  
`myVid.attachVideo(myCam);`

**See also**  
[Af2Camera.index](https://github.com/affluxis/af2_cscjs/wiki/Af2Camera.index), [Af2Camera.names](https://github.com/affluxis/af2_cscjs/wiki/Af2Camera.names), [Af2Camera.setMode](https://github.com/affluxis/af2_cscjs/wiki/Af2Camera.setMode), [Af2NetStream.attachAudio](https://github.com/affluxis/af2_cscjs/wiki/Af2NetStream.attachAudio), [Af2System.showSettings](https://github.com/affluxis/af2_cscjs/wiki/Af2System.showSettings), [Af2Video.attachVideo](https://github.com/affluxis/af2_cscjs/wiki/Af2Video.attachVideo)
