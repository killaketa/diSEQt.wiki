# BRSEQ Introduction
BRSEQ stands for Binary Revolution Sequence. Its a MIDI-like format made for the Nintendo Wii with support for more commands than MIDI has while retaining most MIDI event functionality. This gives it the ability to be generated from a MIDI file, but not vice versa without loss of BRSEQ exclusive data.

Unfortunately it can only allocate 16 tracks per BRSEQ file, meaning that converting MIDI files with more than 16 tracks can not be supported.

# BRSEQ File Structure

## RSEQ Chunk
### What is the RSEQ chunk?
The RSEQ chunk contains information about the whole BRSEQ file, such as where the DATA and LABL chunks are located, the file size in bytes, and the endian the values are stored as. It serves as the record keeper for important offsets and information about the file.

### Pseudocode
The RSEQ chunk can be defined as the following C-like pseudocode:

```c
unsigned char RSEQStr[4] = "RSEQ"; // Always RSEQ without null terminating char.
uint16_t Endian; // A Big Endian file uses the value of 0xFEFF. A Little Endian file uses the value of 0xFFFE.
uint16_t VersionNumber = 1; // Always 1 in Little Endian
uint32_t SizeOfFile; // Size of BRSEQ file in bytes.
uint16_t SizeOfRSEQChunk = 32; // RSEQ chunk is always 32 bytes.
uint16_t NumberOfChunks = 2; // Number of Chunks after the RSEQ chunk. Always 2.
uint32_t DATAChunkOffset = 32; // DATA chunk always starts at 32 bytes from the start of the file since the RSEQ chunk is always 32 bytes long.
uint32_t DATAChunkSize; // Size of the DATA chunk in bytes.
uint32_t LABLChunkOffset; // Offset to the LABL chunk from start of file in bytes.
uint32_t LABLChunkSize; // Size of the LABL chunk in bytes.

// To explain the Endian variable a bit more, it determines if all of the BRSEQ file values are written in Big or Little Endian.
// For example say we were writing 1 as a uint16_t in Big Endian, it would be stored as the hexadecimal 0x0001.
// If I did the same thing in Little Endian then 1 would be stored as 0x0100.

// Pretend the DATA chunk is just parsed now, its end offset is known as the variable DATAChunkEnd
DATAChunkSize = DATAChunkEnd - DATAChunkOffset;

// Pretend the LABL chunk is just parsed now, its end offset is known as the variable LABLChunkEnd
LABLChunkOffset = SizeOfRSEQChunk + DATAChunkSize;
LABLChunkSize = LABLChunkEnd - LABLChunkOffset;


```


## DATA Chunk
### What is the DATA chunk?
The DATA chunk of a BRSEQ contains all of the BRSEQ commands (such as notes, volume/tempo changes, jumps, etc.) as a series of bytes. After the first 12 bytes of the chunk is where the BRSEQ commands section gets stored. Unlike the RSEQ chunk it is not of a fixed size and varies from file to file due to the BRSEQ commands section.

### What is the Commands Section?
The commands section is (as the name implies) where the BRSEQ commands get stored in the DATA chunk. Commands are stored as single byte representations of their text equivalent.


Examples:<br />
volume = 0xC1<br />
wait = 0x80<br />
prg = 0x81<br />
opentrack = 0x88<br />

### Pseudocode
The DATA chunk can be defined as the following C-like pseudocode:

```c
unsigned char DATAStr[4] = "DATA"; // Always DATA without null terminating char.
uint32_t SizeOfDATAChunk; // Size of the DATA chunk in bytes.
uint32_t OffsetToCmds = 12; // Offset to the start of the DATA chunks commands, always 12.

// CommandsSection is encoded into from a text filestream, converting the text commands and their arguments into bytes.
// Pretend the size of the CommandsSection is known as the variable CmdsSecSize
SizeOfDATAChunk = CmdsSecSize + 12; // Add 12 as we're accounting for the entire chunk, not just the CommandsSection size.
unsigned char* CommandsSection = calloc(sizeof(unsigned char), CmdsSecSize);

// From here the buffer CommandsSection would be written into by a loop/function which parses a text format containing BRSEQ commands.
```


## LABL Chunk
### What is the LABL chunk?
The LABL chunk contains Labels*, the BRSEQ equivalent of MIDI tracks, and how many of them there are.

### What is a Label?
A label is (essentially) another word for track. Each label represents a track name and its offset from the start of the previously mentioned CommandsSection chunk of bytes in the DATA chunk.

### Pseudocode
The LABL chunk can be defined as the following C-like pseudocode:

```c
typedef struct{
    uint32_t DATACmdsOffset; // Offset to the tracks BRSEQ commands relative to the start of the DATA chunks commands section.
    uint32_t LabelStringLen; // Length of the Labels string without a null terminating byte.
    char String[LabelStringLen]; // Name of the Label.
}label_t;

unsigned char LABLStr[4] = "LABL"; // Always LABL without null terminating char.
uint32_t SizeOfLABLChunk; // Size of the LABL chunk in bytes.
uint32_t NumberOfLabels; // Offset to the start of the DATA chunks commands, always 12.
uint32_t LabelOffset[NumberOfLabels]; // Offset to the label struct from offset 0x08 relative to the start of the LABL chunk.
label_t Labels[NumberOfLabels]; // Section containing all of the label_t structs.

// End of file, LABL chunk is the last chunk.
```
