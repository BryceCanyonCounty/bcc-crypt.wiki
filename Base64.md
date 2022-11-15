## What is a Base64
In [computer programming](https://en.wikipedia.org/wiki/Computer_programming), Base64 is a group of [binary-to-text encoding](https://en.wikipedia.org/wiki/Binary-to-text_encoding) schemes that represent [binary data](https://en.wikipedia.org/wiki/Binary_data) (more specifically, a sequence of 8-bit [bytes](https://en.wikipedia.org/wiki/Byte)) in sequences of 24 [bits](https://en.wikipedia.org/wiki/Bit) that can be represented by four 6-bit Base64 digits.

Common to all binary-to-text encoding schemes, Base64 is designed to carry data stored in binary formats across channels that only reliably support text content. Base64 is particularly prevalent on the [World Wide Web](https://en.wikipedia.org/wiki/World_Wide_Web)[[1]](https://en.wikipedia.org/wiki/Base64#cite_note-1) where one of its uses is the ability to embed [image files](https://en.wikipedia.org/wiki/Image_files) or other binary assets inside textual assets such as [HTML](https://en.wikipedia.org/wiki/HTML) and [CSS](https://en.wikipedia.org/wiki/CSS) files.[[2]](https://en.wikipedia.org/wiki/Base64#cite_note-2)

## How to use
```lua
local encrypted= crypt.base64.encrypt('hello world')
print(encrypted)

local decrypted = crypt.base64.decrypt(encrypted)
print(decrypted )
```