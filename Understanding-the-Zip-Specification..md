I will attempt to teach you all how this beautiful specification is made. We have to understand what I'm saying comes directly from [APPNOTE.TXT](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT), which is the official documentation on the Zip architecture.

Lets get a few things down, a Zip file is kind of structured weird in terms of file formats. Normally a file would have an indicator of what it is in the first few bytes. But Zip does this a little backwards, they put all of the identifying information towards the end to make appending new files onto it easy.

_Well how is it easy that way?_
---
Well lets not get ahead of our selves, first we need to talk structure.

There are two different types of Zip files, Zip32 and Zip64. In the most simple terms the differences are how big the file is and how many entries is can handle. Zip32 is using a 32bit architecture, while Zip64 is using the 64bit architecture. This means they are going to be the same specification but different to parse. But all multi-byte values are stored in little-endian byte order.

In Zip32 we only have a "End of Central Directory"(EOCD), this gives us multi "values" and is 22 bytes long. In a visualized manner the structure looks like this:
```text
End of Central Directory[
// offset : amount of bytes
    0 : 2 // EOCD signature 0x06054b50
    4 : 2 // Number of this disk
    6 : 2 // Disk where central directory starts
    8 : 2 // Number of central directory records on this disk
    10 : 2 // Total number of central directory records
    12 : 4 // Size of central directory
    16 : 4 // Offset of start of central directory.
    20 : 2 // Comment length (n)
    22 : n // Comment
]
```
If this doesn't help you let I will always write what it would look like in code for you.
<details>

<summary>Code...</summary>

```java
public static void main(String[] args) {
    final long eocdSignature = 0x06054b50;
    
    byte[] eocdBuffer = new byte[22];
    // Assume we populate this buffer.
    
    int possibleSignature = ((eocdBuffer[0] & 0xFF)) | // This is a little Endian the manual way.
            ((eocdBuffer[1] & 0xFF) << 8) |
            ((eocdBuffer[2] & 0xFF) << 16) |
            ((eocdBuffer[3] & 0xFF) << 24);
    
    if (possibleSignature != eocdSignature) {
        return; // This is important
    }
    
    // We do shorts because 2 byte values are represented in java as a short.
    short numberOfThisDisk = (short) (((eocdBuffer[4] & 0xFF)) | // This is also a Little Endian the manual way.
            ((eocdBuffer[5] & 0xFF) << 8));
    
    short diskWhereCentralDirectoryStarts = (short) (((eocdBuffer[6] & 0xFF)) | 
            ((eocdBuffer[7] & 0xFF) << 8));
    
    short numberOfCentralDirectoryRecordsOnThisDisk = (short) (((eocdBuffer[8] & 0xFF)) | 
            ((eocdBuffer[9] & 0xFF) << 8));
    
    short totalNumberOfCentralDirectories = (short) (((eocdBuffer[10] & 0xFF)) | 
            ((eocdBuffer[11] & 0xFF) << 8));
    
    int sizeOfCentralDirectory = ((eocdBuffer[12] & 0xFF)) | 
            ((eocdBuffer[13] & 0xFF) << 8) |
            ((eocdBuffer[14] & 0xFF) << 16) |
            ((eocdBuffer[15] & 0xFF) << 24);
    
    int offsetOfFirstCentralDirectory = ((eocdBuffer[16] & 0xFF)) |
            ((eocdBuffer[17] & 0xFF) << 8) |
            ((eocdBuffer[18] & 0xFF) << 16) |
            ((eocdBuffer[19] & 0xFF) << 24);
    
    short commentLength = (short) (((eocdBuffer[20] & 0xFF)) |
            ((eocdBuffer[21] & 0xFF) << 8));
    
    byte[] comment = new byte[commentLength];
    // Assume we then populate this array.
}
```
</details>

As we think of it now, the End of Central Directory can be thought of as a table of contents, but instead of holding the data directly
it points you in the direction of where the Central Directory records start.

# Understanding the Central Directory

The Central Directory is a detailed description of a file, the table looks like this:
```text
Central Directory Record [
// offset : amount of bytes
    0 : 4 // Central Directory signature 0x02014b50
    4 : 2 // Version made by
    6 : 2 // Version needed to extract
    8 : 2 // General purpose bit flag
    10 : 2 // Compression method
    12 : 2 // Last mod file time
    14 : 2 // Last mod file date
    16 : 4 // CRC-32 checksum
    20 : 4 // Compressed size
    24 : 4 // Uncompressed size
    28 : 2 // File name length (n)
    30 : 2 // Extra field length (m)
    32 : 2 // File comment length (k)
    34 : 2 // Disk number start
    36 : 2 // Internal file attributes
    38 : 4 // External file attributes
    42 : 4 // Offset of local file header
    46 : n // File name
    46+n : m // Extra field
    46+n+m : k // File comment
]
```
<details>

<summary>Code...</summary>

```java
public static void main(String[] args) {
    final long cdSignature = 0x02014b50;
    
    byte[] cdBuffer = new byte[46];
    // Assume we populate this buffer.
    
    int possibleSignature = ((cdBuffer[0] & 0xFF)) | // This is a little Endian the manual way.
            ((cdBuffer[1] & 0xFF) << 8) |
            ((cdBuffer[2] & 0xFF) << 16) |
            ((cdBuffer[3] & 0xFF) << 24);
    
    if (possibleSignature != cdSignature) {
        return; // This is important
    }
    
    short versionMadeBy = (short) (((cdBuffer[4] & 0xFF)) |
            ((cdBuffer[5] & 0xFF) << 8));
    
    short versionNeededToExtract = (short) (((cdBuffer[6] & 0xFF)) |
            ((cdBuffer[7] & 0xFF) << 8));
    
    short generalPurposeBitFlag = (short) (((cdBuffer[8] & 0xFF)) |
            ((cdBuffer[9] & 0xFF) << 8));
    
    short compressionMethod = (short) (((cdBuffer[10] & 0xFF)) |
            ((cdBuffer[11] & 0xFF) << 8));
    
    short fileLastModifiedTime = (short) (((cdBuffer[12] & 0xFF)) |
            ((cdBuffer[13] & 0xFF) << 8));
    
    short fileLastModifiedDate = (short) (((cdBuffer[14] & 0xFF)) |
            ((cdBuffer[15] & 0xFF) << 8));
    
    int crc32Checksum = ((cdBuffer[16] & 0xFF)) | 
            ((cdBuffer[17] & 0xFF) << 8) |
            ((cdBuffer[18] & 0xFF) << 16) |
            ((cdBuffer[19] & 0xFF) << 24);
    
    int compressedSize = ((cdBuffer[20] & 0xFF)) | 
            ((cdBuffer[21] & 0xFF) << 8) |
            ((cdBuffer[22] & 0xFF) << 16) |
            ((cdBuffer[23] & 0xFF) << 24);

    int uncompressedSize = ((cdBuffer[24] & 0xFF)) |
            ((cdBuffer[25] & 0xFF) << 8) |
            ((cdBuffer[26] & 0xFF) << 16) |
            ((cdBuffer[27] & 0xFF) << 24);
    
    short nameLength = (short) (((cdBuffer[28] & 0xFF)) |
            ((cdBuffer[29] & 0xFF) << 8));
    short extraFieldLength = (short) (((cdBuffer[30] & 0xFF)) |
            ((cdBuffer[31] & 0xFF) << 8));
    short commentLength = (short) (((cdBuffer[32] & 0xFF)) |
            ((cdBuffer[33] & 0xFF) << 8));
    
    short diskNumberWhereFileStarts = (short) (((cdBuffer[34] & 0xFF)) |
            ((cdBuffer[35] & 0xFF) << 8));
    
    short internalFileAttributes = (short) (((cdBuffer[36] & 0xFF)) |
            ((cdBuffer[37] & 0xFF) << 8));
    
    int externalFileAttributes = ((cdBuffer[38] & 0xFF)) |
            ((cdBuffer[39] & 0xFF) << 8) |
            ((cdBuffer[40] & 0xFF) << 16) |
            ((cdBuffer[41] & 0xFF) << 24);
    
    int localFileHeaderOffset = ((cdBuffer[42] & 0xFF)) |
            ((cdBuffer[43] & 0xFF) << 8) |
            ((cdBuffer[44] & 0xFF) << 16) |
            ((cdBuffer[45] & 0xFF) << 24);
}
```
</details>

For every file you have in the Zip there will be a Central Directory for it. They tell you detailed information about the file and point you to the LocalFileHeader offset.

But HEY what about those weird values called _External File Attributes_ and _Internal File Attributes_ or a _General Purpose Bit flag_.
Well I would rather not explain it but let's go:

<details>

<summary>Other values...</summary>

### Internal File Attributes
This can be considered a small hint on how the file is used, or previously used. If the lowest bit is set to 0 the file is ASCII or text.
If not set the file is binary...

What a massive help that was.

### External File Attributes
This usually represents system-level metadata, such as permissions or file types. This is OS dependent.

### General Purpose Bit Flag
We are dealing with bits here so it is going to get confusing.

---
Bit 0: File is Encrypted.
- 0 File is not encrypted.
- 1 File is encrypted using a password-based encryption scheme.
---
Bit 1: Compression Option.
- 0 Normal Compression.
- 1 Maximum compression for method that support it.
---
Bit 2: Compression Option.
- 0 Normal Compression.
- 1 Fast compression for methods that support it.
---
Bit 3: Data Descriptor.
- 0 No data descriptor present.
- 1 A data descriptor is present after the file data.
---
Bit 4: Enhanced Deflation
- 0 Normal Deflate compression.
- 1 Enhanced deflation (specific to Deflate64)
---
Bit 5: Compression Patched Data.
- 0 Normal Data.
- 1 File contains compressed patched data.
---
Bit 6: UTF-8 Encoding
- 0 File name and comments use local character encoding.
- 1 File names and comments are encoded in UTF-8.
---
Bit 7: Reserved for Strong Encryption
- 0 No strong encryption.
- File uses strong encryption.
---
Bit 8 - 10: unused

---
Bit 11: Language Encoding Flag (EFS)
- EFS (Extended File System) is not used.
- EFS is used.
---
Bit 12: Mask Header Values
- 0 Header values are not masked.
- 1 All header values are masked to prevent the exposure of sensitive data.
---
Bit 13 - 15: Reserved for PKWARE use
</details>

# Understanding the Local File

A Local file is where the data is, this will contain some meta-data also like:
```text
Local File Header [
// offset : amount of bytes
    0 : 4 // Local file header signature 0x04034b50
    4 : 2 // Version needed to extract
    6 : 2 // General purpose bit flag
    8 : 2 // Compression method
    10 : 2 // Last mod file time
    12 : 2 // Last mod file date
    14 : 4 // CRC-32 checksum
    18 : 4 // Compressed size
    22 : 4 // Uncompressed size
    26 : 2 // File name length (n)
    28 : 2 // Extra field length (m)
    30 : n // File name
    30+n : m // Extra field
]
```
<details>

<summary>Code...</summary>

```java
public static void main(String[] args) {
    final long lfSignature = 0x04034b50;

    byte[] lfBuffer = new byte[46];
    // Assume we populate this buffer.

    int possibleSignature = ((lfBuffer[0] & 0xFF)) | // This is a little Endian the manual way.
            ((lfBuffer[1] & 0xFF) << 8) |
            ((lfBuffer[2] & 0xFF) << 16) |
            ((lfBuffer[3] & 0xFF) << 24);

    if (possibleSignature != lfSignature) {
        return; // This is important
    }
    
    short versionNeededToExtract = (short) (((lfBuffer[4] & 0xFF)) |
            ((lfBuffer[5] & 0xFF) << 8));

    short generalPurposeBitFlag = (short) (((lfBuffer[6] & 0xFF)) |
            ((lfBuffer[7] & 0xFF) << 8));

    short compressionMethod = (short) (((lfBuffer[8] & 0xFF)) |
            ((lfBuffer[9] & 0xFF) << 8));

    short fileLastModifiedTime = (short) (((lfBuffer[10] & 0xFF)) |
            ((lfBuffer[11] & 0xFF) << 8));

    short fileLastModifiedDate = (short) (((lfBuffer[12] & 0xFF)) |
            ((lfBuffer[13] & 0xFF) << 8));

    int crc32Checksum = ((lfBuffer[14] & 0xFF)) |
            ((lfBuffer[15] & 0xFF) << 8) |
            ((lfBuffer[16] & 0xFF) << 16) |
            ((lfBuffer[17] & 0xFF) << 24);

    int compressedSize = ((lfBuffer[18] & 0xFF)) |
            ((lfBuffer[19] & 0xFF) << 8) |
            ((lfBuffer[20] & 0xFF) << 16) |
            ((lfBuffer[21] & 0xFF) << 24);

    int uncompressedSize = ((lfBuffer[22] & 0xFF)) |
            ((lfBuffer[23] & 0xFF) << 8) |
            ((lfBuffer[24] & 0xFF) << 16) |
            ((lfBuffer[25] & 0xFF) << 24);

    short nameLength = (short) (((lfBuffer[26] & 0xFF)) |
            ((lfBuffer[27] & 0xFF) << 8));
    short extraFieldLength = (short) (((lfBuffer[28] & 0xFF)) |
            ((lfBuffer[29] & 0xFF) << 8));
    
    byte[] compressedData = new byte[compressedSize];
    // We then read nameLength + extraFieldLength + 30 to find the start of the compressed data.
}
```

</details>


You might be asking why is there the same data inside the Local File Header that is inside the Central Directory for said file.
Well I got a FANTASTIC answer for you: The data can be different in each...

Yeah, apparently a Central Directory can point to a Local File that does not have the same data, for you know the fun of it.

This is my conclusion of the Zip32 Specification. This might be updated the more I look at this and find error or just misinformation. 
Please contact me at discord: `cryrobytenoonehere` if I failed to explain it in enough detail or if I'm plain wrong.
