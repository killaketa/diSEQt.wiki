# Data Types
All data types follow this table for value range unless stated otherwise. Please adhere to this strictly when creating XMLSEQ files.
| Name | Byte Width | Value Range |
| --- | --- | --- |
| Byte | 1 | 0 to 127 |
| SByte | 1 | -128 to 127 |
| Int16 | 2 | -32768 to 32767 |
| VLQ | Variable | 0 to ∞ |

# Prefix Commands

# Standard Commands
| BRSEQ Command Byte | Command Name | Arguments | Description | Argument Usage |
| --- | --- | --- | --- | --- |
| <0x80 | cnm1 - cn9 | Byte + VLQ | Plays a note. | Byte = Velocity <br> VLQ = Note Hold Time |
| 0x80 | wait | VLQ | Waits for the defined time. | VLQ = Wait Time |
| 0x81 | prg | VLQ | Sets the program number (Instrument ID in RBNK file) to be used. | VLQ = Program Number |
| 0x88 | opentrack | Byte + String | Open a track at the given offset tag. | Byte = Track Number <br> String = Offset Tag Name |
| 0x89 | jump | String | Jump to the given offset tag. | String = Offset Tag Name |
| 0x8a | call | String | Call the given offset tag (push stack). | String = Offset Tag Name |
| 0xB0 | timebase | Byte | Time base (quarter note resolution). | Byte = Time |
| 0xB1 | envhold | Byte | Envelope Hold. | Byte = Time |
| 0xB2 | monophonic_bool | Byte | Makes the sequence monophonic. | Byte = false or true <br> false = <64 <br> true = >64 |
| 0xB3 | velocityrange | Byte | Velocity Range (not MKW compatible). | Byte = Velocity Range Max |
| 0xC0 | pan | Byte | Pan. | Byte = 0 to 127 <br> 0 = Left Stereo <br> 127 = Right Stereo |
| 0xC1 | volume | Byte | Volume. | Byte = Volume Amount |
| 0xC2 | mainvolume | Byte | Main Volume. | Byte = Main Volume Amount |
| 0xC3 | transpose | SByte | Transpose. | SByte = Transpose Pitch |
| 0xC4 | pitchbend | SByte | Pitchbend. | SByte = Pitch |
| 0xC5 | bendrange | Byte | Pitchbend Range. | Byte = Pitchbend Range |
| 0xC6 | prio | Byte | Priority. | Byte = Priorite Value |
| 0xC7 | notewait_bool | Byte | Wait for note to complete before moving to next command. | Byte = false or true <br> false = 0 <br> true = 1 |
| 0xC8 | tie_bool | Byte | "Ties" notes together when enabled (keeps playing even after defined note command length). | Byte = false or true <br> false = 0 <br> true = 1 |
| 0xC9 | prtmnto | Byte | Use Portamento (pitch sliding time). | Byte = Start Key |
| 0xCA | moddepth | Byte | Modulation Depth. | Byte = Modulation Depth |
| 0xCB | modspeed | Byte | Modulation Speed. | Byte = Modulation Speed |
| 0xCC | modtype | Byte | Modulation Type. | Byte = 0 to 2 <br> 0 = Modulate Pitch <br> 1 = Modulate Volume <br> 2 = Modulate Pan |
| 0xCD | modrange | Byte | Modulation Range. | Byte = Modulation Range |
| 0xCE | prtmnto_bool | Byte | Portamento Disable/Enable. | Byte = false or true <br> false = 0 <br> true = 1 |
| 0xCF | prtmntotime | Byte | Portamento Time. | Byte = 0-255 |
| 0xD0 | attack | 

# Extended Commands
