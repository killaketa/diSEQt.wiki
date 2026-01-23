# Data Types
All data types follow this table for value range unless stated otherwise. Please adhere to this strictly when creating XMLSEQ files.
| Name | Byte Width | Value Range |
| --- | --- | --- |
| Byte | 1 | 0 to 127 |
| SByte | 1 | -128 to 127 |
| Int16 | 2 | -32768 to 32767 |
| UInt16 | 2 | 0 to 65535 |
| VLQ | Variable | 0 to ∞ |

# Prefix Commands
Prefix commands are special commands which can modify the argument of a command. Their arguments come after the affected command.
They do have some special exceptions though.

**Prefixed note commands keep their velocity Byte argument. The wait length VLQ is replaced by the prefix commands variables.**
```
notename::rand velocity, randMin, randMax
notename::var velocity, prefixVarIndex
```

**Prefixed extended commands keep their variable index Byte argument. The Int16 gets replaced by the prefix commands variables.**
```
cmp_eq::rand varIndex, randMin, randMax
cmp_eq::var varIndex, prefixVarIndex
```

**If a prefix command says it doesn't effect arguments then the original commands arguments must still be written.**
```
volume::time volNum, timeVal
volume::timerand volNum, minRandTime, maxRandTime
volume::timevar volNum, timeVarIndex
```

**Prefix commands are really powerful if grouped with extended commands.**

The below example shows a random program decider made with extended and prefix commands.
```
setvar::rand 10, 0, 1
cmp_eq 10, 1
jump::if PRG2
prg 1
jump SkipPRG2
<offset name="PRG2"/>
prg 2
<offset name="SkipPRG2"/>
```

**Prefix commands can stack up to 3.**
```
volume::rand::time::if volNum, randMin, randMax, timeVal
```

Note: ```::rand``` and ```::var``` can't be stacked together. ```::time```, ```::timerand```, and ```::timevar``` can't be stacked together.


| BRSEQ Command Byte | Command Name | Arguments | Description | Argument Usage |
| --- | --- | --- | --- | --- |
| 0xA0 | ::rand | Int16_1 + Int16_2 | Executes the affected command with a random number between Int16_1 and Int16_2 as the first argument. (Effects Args) | Int16_1 = Min <br> Int16_2 = Max <br> |
| 0xA1 | ::var | Byte | Executes the affected command with the variable pointed to by Byte. (Effects Args) | Byte = Var Index |
| 0xA2 | ::if | N/A | Executes the affected command only if the preceding comparison was true. (Doesn't Effect Args) | N/A |
| 0xA3 | ::time | Int16 | Add a time factor (ex. fade-in) to operations that support it. (Doesn't Effect Args) | Int16 = Time |
| 0xA4 | ::timerand | Int16_1 + Int16_2 | Add a random number between Int16_1 and Int16_2 as a time factor (ex. fade-in) to operations that support it. (Doesn't Effect Args) | Int16_1 = Min <br> Int16_2 = Max |
| 0xA5 | ::timevar | Byte | Add the variable pointed to by Byte as a time factor (ex. fade-in) to operations that support it. (Doesn't Effect Args) | Byte = Var Index |

# Standard Commands
| BRSEQ Command Byte | Command Name | Arguments | Description | Argument Usage |
| --- | --- | --- | --- | --- |
| 0x00 - 0x7F | cnm1 - gn9 | Byte + VLQ | Plays a note. (Refer to [Note Commands](#note-commands) for more info) | Byte = Velocity <br> VLQ = Note Hold Time |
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
| 0xC6 | prio | Byte | Priority. | Byte = Priority Value |
| 0xC7 | notewait_bool | Byte | Wait for note to complete before moving to next command. | Byte = false or true <br> false = 0 <br> true = 1 |
| 0xC8 | tie_bool | Byte | "Ties" notes together when enabled (keeps playing even after defined note command length). | Byte = false or true <br> false = 0 <br> true = 1 |
| 0xC9 | prtmnto | Byte | Use Portamento (pitch sliding time). | Byte = Start Key |
| 0xCA | moddepth | Byte | Modulation Depth. | Byte = Modulation Depth |
| 0xCB | modspeed | Byte | Modulation Speed. | Byte = Modulation Speed |
| 0xCC | modtype | Byte | Modulation Type. | Byte = 0 to 2 <br> 0 = Modulate Pitch <br> 1 = Modulate Volume <br> 2 = Modulate Pan |
| 0xCD | modrange | Byte | Modulation Range. | Byte = Modulation Range |
| 0xCE | prtmnto_bool | Byte | Portamento Disable/Enable. | Byte = false or true <br> false = 0 <br> true = 1 |
| 0xCF | prtmntotime | Byte | Portamento Time. | Byte = 0-255 |
| 0xD0 | attack | SByte | Attack (time until full amplitude is reached). | SByte = -1 to 127 |
| 0xD1 | decay | SByte | Decay (time until the sustain amplitude is reached after full amplitude) | SByte = -1 to 127 |
| 0xD2 | sustain | SByte | Sustain Level. | SByte = -1 to 127 |
| 0xD3 | release | SByte | Release (time between a key release and zero amplitude). | SByte = -1 to 127 |
| 0xD4 | loopstart | Byte | Loop Start. | Byte = Times to loop <br> (0 = infinite) |
| 0xD5 | volume2 | Byte | Volume 2 (Total volume = Volume 1 * Volume 2) | Byte = Volume 2 |
| 0xD6 | printvar | Byte | Prints variable index, used for debugging. | Byte = Variable Index |
| 0xD7 | srndpan | Byte | Surround Sound Pan. | Byte = 0 to 127 <br> 0 = Front Surround <br> 127 = Back Surround |
| 0xD8 | lpfcutoff | Byte | LPF cut-off frequency. | Byte = 0 to 127 <br> 0 = Low Pass Filter Applied Max <br> 127 = Low Pass Filter Released Max |
| 0xD9 | fxsenda | Byte | FXSend A. | Byte = Data Amount |
| 0xDA | fxsendb | Byte | FXSend B. | Byte = Data Amount |
| 0xDB | mainsend | Byte | Main Send. (Volume?) | Byte = Volume(?) |
| 0xDC | initpan | Byte | Initial Pan. Changes pan without affecting other playing notes. | Byte = 0 to 127 <br> 0 = Left Stereo <br> 127 = Right Stereo |
| 0xDD | mute | Byte | Mute Disable/Enable. | Byte = false or true <br> false = 0 <br> true = 1 |
| 0xDE | fxsendc | Byte | FXSend C. | Byte = Data Amount |
| 0xDF | damper | Byte | Sustain Pedal Disable/Enable. | Byte = false or true <br> false = <64 <br> true = >64 |
| 0xE0 | moddelay | Int16 | Modulation Delay. | Int16 = 0 to 32767 |
| 0xE1 | tempo | Int16 | Change the tempo of the stream. | Int16 = 0 to 1023 |
| 0xE3 | sweeppitch | Int16 | Sweeps the pitch of a note to the specified pitch. | Int16 = Pitch |
| 0xFC | loopend | N/A | End of a loop. | N/A |
| 0xFD | return | N/A | Return (pop stack). | N/A |
| 0xFE | alloctrack | Int16 | Allocate up to 16 tracks with an Int16 bitmask (written in XMLSEQ as 16 bits of binary). Track 1 is always allocated. | Int16 = Bitmask <br> MSB is Track 16 <br> LSB is Track 1 |
| 0xF0 | N/A | Byte + Byte + Int16 | Extended command initializer byte. | Byte[0] is the command <br> Byte[1] is the variable index <br> Int16 is the value |

## Note Commands
Notes range from ```cnm1``` to ```gn9```, with ```cn4``` being the note middle C.

Looking at the note command we can easily understand what is being played, lets take a look at the previously mentioned ```cn4``` command.<br>
The ```c``` means it is playing a C note.<br>
The ```n``` means it is a "normal" note (meaning not sharp).<br>
The ```4``` means it is in the 4th octave.

The ```n``` in a note command can be replaced with ```s``` to make the note sharp. For example a middle C sharp would be ```cs4```. This only works with notes that can be sharp (C,D,F,G,A).

```m1``` notes are the lowest possible notes, with the lowest possible note being ```cnm1``` (```0x00``` in hex).<br>
They follow the same naming convention as ```cn0```-```gn9``` but replace the octave with ```m1```.

Refer to the image below for a visual of each command and its note.

![diSEQt-Notes](https://github.com/user-attachments/assets/71096e51-fa4f-43cd-9368-a39192905877)


# Extended Commands
Extended commands start with the standard command byte ```0xF0```. Every extended command (other than userproc) has 2 arguments, Byte and Int16.

Byte is the variable index that will called, operated on, and saved to.<br>
Int16 is the value that will be operated with.

For the purpose of this table presume Var[Byte] is the value of the variable that variable index Byte points to. Also presume Var[Byte] is an Int16 value.

| BRSEQ Command Byte | Command Name | Arguments | Description | Argument Operation |
| --- | --- | --- | --- | --- |
| 0x80 | setvar | Byte + Int16 | Sets the variable pointed to by Byte to Int16. | Var[Byte] = Int16 |
| 0x81 | addvar | Byte + Int16 | Add Int16 to the variable pointed to by Byte. | Var[Byte] += Int16 |
| 0x82 | subvar | Byte + Int16 | Subtract Int16 from the variable pointed to by Byte. | Var[Byte] -= Int16 |
| 0x83 | mulvar | Byte + Int16 | Multiply the variable pointed to by Byte by Int16. | Var[Byte] *= Int16 |
| 0x84 | divvar | Byte + Int16 | Divide the variable pointed to by Byte by Int16. | Var[Byte] /= Int16 |
| 0x85 | binshiftvar | Byte + Int16 | Binary shift left (right if Int16 is negative) the variable pointed to by Byte by Int16. | if Int16 is positive <br> Var[Byte] <<=  Int16 <br> if Int16 is negative <br> Var[Byte] >>= (Int16 * -1) |
| 0x86 | randvar | Byte + Int16 | Set the variable pointed to by Byte to a random number between 0 and Int16. | Var[Byte] = rand(Int16) |
| 0x87 | binandvar | Byte + Int16 | Binary and the variable pointed to by Byte by Int16. | Var[Byte] &= Int16 |
| 0x88 | binorvar | Byte + Int16 | Binary or the variable pointed to by Byte by Int16. | Var[Byte] \|= Int16 |
| 0x89 | binxorvar | Byte + Int16 | Binary xor the variable pointed to by Byte by Int16. | Var[Byte] ^= Int16 |
| 0x8A | notvar | Byte + Int16 | Negate (bitflip) Int16 then assign it to the variable pointed to by Byte. | Var[Byte] = ~Int16 |
| 0x8B | modvar | Byte + Int16 | Modulo the variable pointed to by Byte by Int16. | Var[Byte] %= Int16 |
| 0x90 | cmp_eq | Byte + Int16 | Check if the variable pointed to by Byte is the same as Int16. | Var[Byte] == Int16 |
| 0x91 | cmp_ge | Byte + Int16 | Check if the variable pointed to by Byte is greater than or equal to Int16. | Var[Byte] >= Int16 |
| 0x92 | cmp_gt | Byte + Int16 | Check if the variable pointed to by Byte is greater than Int16. | Var[Byte] > Int16 |
| 0x93 | cmp_le | Byte + Int16 | Check if the variable pointed to by Byte is less than or equal to Int16. | Var[Byte] <= Int16 |
| 0x94 | cmp_lt | Byte + Int16 | Check if the variable pointed to by Byte is less than Int16. | Var[Byte] < Int16 |
| 0x95 | cmp_ne | Byte + Int16 | Check if the variable pointed to by Byte is not the same as Int16. | Var[Byte] != Int16 |
| 0xE0 | userproc | UInt16 | Start user process function with a process index. | UInt16 = User Process Index |

# Track Name Commands

Track name commands impact the compilation of the BRSEQ with the specified commands functionality. To use them just add the command to the beginning of your track name within the command braces `!{}`. You can chain multiple commands by separating them with `|` within the command braces.
See the example below for usage in an XMLSEQ file.
```xml
<newtrack name="!{cmd|cmd2}Name-Of-Track">
    ...
</newtrack>
```

| Command Name | Functionality |
| --- | --- |
| le | Excludes the <newtrack> tag from the LABL chunk on compilation. Commands within the <newtrack> tag will still be compiled into the DATA chunk. |