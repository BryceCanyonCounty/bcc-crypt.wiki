## What is it?

LibDeflate is pure Lua compressor and decompressor with high compression ratio, which compresses almost as good as [zlib](https://github.com/madler/zlib).

This the following compression formats:
- DEFLATE, as defined by the specification [RFC1951](https://tools.ietf.org/html/rfc1951). DEFLATE is the default compression method of ZIP.
- zlib, as defined by the specification [RFC1950](https://tools.ietf.org/html/rfc1950). zlib format uses DEFLATE formats to compress data and adds several bytes as headers and checksum.

## How to use
```lua

local example_input = "12123123412345123456123456712345678123456789"

--- Compress using raw deflate format
local compress_deflate = LibDeflate:CompressDeflate(example_input)

-- decompress
local decompress_deflate = LibDeflate:DecompressDeflate(compress_deflate)

-- Then decompress it
local decompress_deflate = LibDeflate:DecompressDeflate(data_decoded_WoW_addon)

assert(decompress_deflate == example_input)

-- The compressed output is not printable. EncodeForPrint will convert to
-- a printable format, in case you want to export to the user to
-- copy and paste. This encoding will make the data 25% bigger.
local printable_compressed = LibDeflate:EncodeForPrint(compress_deflate)

-- DecodeForPrint to convert back.
-- DecodeForPrint will remove prefixed and trailing control or space characters
-- in the string before decode it.
LibDeflate:DecodeForPrint(printable_compressed)
```