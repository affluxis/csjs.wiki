**Usage**  
`myVideoObject.attachVideo(source | undefined)`

**Parameters**  
`source` - A Af2NetStream or Af2Camera object that is playing or capturing video data, respectively. To drop the connection to the Af2Video object, pass undefined for source.

**Description**  
Method; specifies a video stream (source) to be displayed within the boundaries of the Af2Video object. The video stream is either a Af2NetStream object being displayed by means of the `Af2NetStream.play` command (requires a serer), a Af2Camera object, or undefined. If source is undefined, video is no longer played within the Af2Video object.

**Note**  
Due to platform limitations, only a single instance of Af2Video with Af2Camera may be used on a non-desktop device.

**Example**  
The following example plays live video locally, without the need for the server.

`myCam = Af2Camera.get();`  
`myVid.attachVideo(myCam); // myVid is a Af2Video object`

The following example shows how to publish a video, and then play it back.

`// This script publishes a video`  
`connection = new Af2NetConnection();`  
`connection.connect('subdomain.domain.com/allAboutMe/mySpeech');`  
`publishStream = new Af2NetStream(connection);`  
`publishStream.publish('allAboutMe');`  
`publishStream.attachVideo(Af2Camera.get());`  
  
`// This script plays a live feed`  
`connection = new Af2NetConnection();`  
`connection.connect('subdomain.domain.com/allAboutMe/mySpeech');`  
`subscribeStream = new Af2NetStream(connection);`  
`subscribeStream.play('allAboutMe');`  
`myVid.attachVideo(subscribeStream);// myVid is a Af2Video object`

**See also**  
[Af2Camera (object)](https://github.com/affluxis/af2_cscjs/wiki/Af2Camera-(object)), [Af2NetStream.play](https://github.com/affluxis/af2_cscjs/wiki/Af2NetStream.play), [Af2NetStream.publish](https://github.com/affluxis/af2_cscjs/wiki/Af2NetStream.publish)
