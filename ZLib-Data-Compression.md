## What is it?

This is a library for zlib compression thanks to LibDeflate.

LibDeflate is pure Lua compressor and decompressor with high compression ratio, which compresses almost as good as [zlib](https://github.com/madler/zlib).

This the following compression formats:
- DEFLATE, as defined by the specification [RFC1951](https://tools.ietf.org/html/rfc1951). DEFLATE is the default compression method of ZIP.
- zlib, as defined by the specification [RFC1950](https://tools.ietf.org/html/rfc1950). zlib format uses DEFLATE formats to compress data and adds several bytes as headers and checksum.

## How to use

### Compress and Decompress
```lua

local example_input = "Hello World"

--- Compress using raw deflate format
local compress_deflate = crypt.zlib:CompressDeflate(example_input)

-- Decompress using raw deflate format
local decompress_deflate = crypt.zlib:DecompressDeflate(compress_deflate)
```

### Compress and Decompress for Printing
> The raw deflate compressed output is not printable. EncodeForPrint will convert to a printable format, in case you want to export to the user to copy and paste. _This encoding will make the data 25% bigger._


```lua
local printable_compressed = crypt.zlib:EncodeForPrint(compress_deflate)
print(printable_compressed)
```

> DecodeForPrint to convert back. DecodeForPrint will remove prefixed and trailing control or space characters in the string before decode it.

```lua
local pintable_decompressed = crypt.zlib:DecodeForPrint(printable_compressed)
```