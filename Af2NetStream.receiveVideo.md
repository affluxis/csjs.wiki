**Usage**  
`mystream.receiveVideo(receive)`  

**Parameters**  
`receive` - A Boolean value that specifies whether incoming video plays on the specified stream (`true`) or not (`false`). The default value is `true`.

**Description**  
Method; specifies whether incoming video will play on the specified stream. This method is available only to clients subscribed to the specified stream, not to the stream’s publisher. You can call this method before you call the `Af2NetStream.play` method and actually begin receiving the stream. For example, you can attach this method to a button the user presses to show or hide the incoming video stream.
To stop receiving video, pass `false`.

**See also**  
[Af2NetStream.receiveAudio](https://github.com/affluxis/af2_cscjs/wiki/Af2NetStream.receiveAudio), [Af2NetStream.receiveAudio](https://github.com/affluxis/af2_cscjs/wiki/Af2NetStream.receiveAudio)
