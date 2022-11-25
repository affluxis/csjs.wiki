**Usage**  
`activeMicrophone.name`

**Description**  
Read-only property; a string that specifies the name of the current sound capture device, as returned by the sound capture hardware.

**Example**  
The following example displays the name of the default microphone in the Console window.

`myMic = Af2Microphone.get();`  
`console.log('The microphone name is: ' + myMic.name);`

**See also**  
[Af2Application.onConnect](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.onConnect), [Af2Application.rejectConnection](https://github.com/affluxis/af2_sscjsd/wiki/Af2Application.rejectConnection)
