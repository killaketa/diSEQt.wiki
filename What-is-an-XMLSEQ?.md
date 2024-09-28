# XMLSEQ Introduction
XMLSEQ stands for XML Sequence. It's a file format made and used only by diSEQt to create human readable text representations of BRSEQ files. Each track is decoded in ascending order based off of the DATA chunks commands section offset. This is because BRSEQ files don't read command data based off of track order in the LABL chunk, but rather start from offset 0 of the commands section and read from there.

# XMLSEQ Quick Start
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

## Creating Multiple Tracks
Creating multiple tracks without allocation and jumping in XMLSEQ makes a series of tracks which are played in order. This is undesirable in most cases as tracks are usually used to create simultaneously playing sequences. However this does have its use cases of organizing a single humongous unmanagable track into multiple smaller managable ones.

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

## Creating Multiple Tracks Which Play at the Same Time
To create multiple tracks which play at the same time you must use the commands ```alloctrack```* and ```opentrack```* to allocate the tracks and jump to them to play them. This encodes to a BRSEQ file which plays NewTrack and NewTrack2 at the same time.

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

## Disclaimer
*refer to XMLSEQ commands documentation for usage of command.