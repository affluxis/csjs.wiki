**Usage**  
`mystream.receiveAudio(receive)`  

**Parameters**  
`receive` - A Boolean value that specifies whether incoming audio plays on the specified stream (`true`) or not (`false`). The default value is `true`.

**Description**  
Method; specifies whether incoming audio plays on the specified stream. This method is available only to clients subscribed to the specified stream, not to the stream’s publisher. You can call this method only before you call the `Af2NetStream.play` method and actually begin receiving the stream. For example, you can attach these methods to a button the user clicks to mute and unmute the incoming audio stream.

**See also**  
[Af2NetStream.receiveVideo](https://github.com/affluxis/af2_cscjs/wiki/Af2NetStream.receiveVideo)
