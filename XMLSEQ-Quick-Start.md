# XMLSEQ Introduction
XMLSEQ stands for XML Sequence. It's a file format made and used only by diSEQt to create human readable text representations of BRSEQ files. Each track is decoded in ascending order (start of commands section -> end of commands section) based off of the DATA chunks commands section offset. This is because BRSEQ files don't read command data based off of track order in the LABL chunk, but rather start from offset 0 of the commands section and read from there.

# XMLSEQ Basics
## Creating a Track
To create a new track in XMLSEQ you must use the ```<newtrack>``` tag. It has its name defined with the "name" descriptor.<br />
All tracks must be closed with a ```</newtrack>``` closer tag.

Below is an example of a single track XMLSEQ file.
```xml
<newtrack name="NewTrack">
    volume 127
    cn1 1, 1
    fin
</newtrack>
```

In decoded BRSEQ files you will notice that the ```<newtrack>``` tag has a "dataoffset" descriptor
```xml
<newtrack name="DecodedTrack" dataoffset="100">
```
This is there just to provide information about the decoded BRSEQ file. It and any descriptors after "name" are ignored when encoding the XMLSEQ.

## Creating Multiple Tracks
Creating multiple tracks without allocation and jumping in XMLSEQ makes a series of tracks which are played in order. This is undesirable in most cases as tracks are usually used to create simultaneously playing sequences. However this does have its use cases of organizing a single humongous unmanagable track into multiple smaller managable ones. It also can be used for making multiple tracks which are independently played (i.e. sound effects).

Below is an example of a sequentially playing multiple track XMLSEQ file.
```xml
<newtrack name="Seq1">
    volume 127
    cn1 1, 1
    cn2 1, 1
</newtrack>

<newtrack name="Seq2">
    cn3 1, 1 // continues immediately after Seq1 ends
    fin
</newtrack>
```


Below is an example of a multiple track XMLSEQ file used for sound effects.
```xml
<newtrack name="SFX1">
    volume 127
    cn1 1, 1
    fin // stops the BRSEQ interpreter from playing rest of stream
</newtrack>

<newtrack name="SFX2">
    volume 127 // only plays if called from game code or a jump/call/opentrack
    cn2 1, 1
    fin
</newtrack>
```

## Creating Simultaneously Playing Multiple Tracks
To create multiple tracks which play at the same time you must use the commands ```alloctrack``` and ```opentrack``` to allocate the tracks and jump to them to play them. This encodes to a BRSEQ file which plays NewTrack and NewTrack2 at the same time.

Below is an example of a simultaneously playing multiple track XMLSEQ file.
```xml
<newtrack name="BeginAlloc">
    alloctrack 0000000000000011 // open the first 2 tracks
    opentrack 1, NewTrack2_offset // open track 1 with offset to NewTrack2_offset
</newtrack>

<newtrack name="NewTrack">
    volume 127
    cn1 1, 1
    fin
</newtrack>

<newtrack name="NewTrack2">
    <offset name="NewTrack2_offset"> // is jumped to by opentrack and plays at the same time as NewTrack.
    cn2 1, 1
    fin
</newtrack>
```

## Offset Tags
Some commands such as ```jump```, ```call```, and ```opentrack``` have a variable which is an offset for the BRSEQ interpreter to jump to. When a BRSEQ is parsed into an XMLSEQ all such commands have that offset converted into a string which represents an offset name. That offset then has an offset tag printed to it. But what is an offset tag?

Offset tags are representations of where the command calling the offset name should jump to. An offset tag is created with the following text.
```xml
<offset name="OffsetName"/>
```

As we saw in our [Simultaneously Playing Multiple Tracks](#creating-simultaneously-playing-multiple-tracks) example the name of the tag is used in commands such as ```opentrack``` to use as a jump to point.