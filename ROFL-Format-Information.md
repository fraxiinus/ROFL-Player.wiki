## Data Types
Values are stored as little-endian.
* ubyte - 1 byte
* ushort - 2 bytes
* uint - 4 bytes
* ulong - 8 bytes

# Replay Header

## Magic Number - 6 bytes

The first 4 bytes of any ROFL file are `52 49 4F 54` or "RIOT" followed by 2 empty bytes. ROFL Parser checks if this magic number exists before proceeding with parsing the file.

## File Signature - 256 bytes

The signature is skipped by ROFL Parser

## ReplayLengthFields - 26 bytes

### HeaderLength - ushort
The length in bytes of the File Header (Start of file to end of ReplayLengthFields).

### FileLength - uint
The length of the entire file in bytes.

### MetadataOffset - uint
The offset in bytes from the beginning of the file to the start of the ReplayMatchMetadata.

### MetadataLength - uint
The length in bytes of the ReplayMatchMetadata section.

### PayloadHeaderOffset - uint
The offset in bytes from the beginning of the file to the start of the ReplayPayloadHeader.

### PayloadHeaderLength - uint
The length in bytes of the ReplayPayloadHeader.

### PayloadOffset - uint
The offset in bytes from the beginning of the file to the payload, currently not mapped.