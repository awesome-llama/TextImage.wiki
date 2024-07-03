## What about Unicode characters? 
Why only printable ASCII?
There are many considerations...

- [UTF-8](https://en.wikipedia.org/wiki/UTF-8) is by far the dominant encoding for text and in the format's use case, it's not an option that can be changed. UTF-8 is designed to be compatible with ASCII (which is an encoding not commonly used anymore but is still named as the first 128 characters are encoded identically). The printable ASCII characters (which are part of this overlap in encoding) take up 1 byte each in UTF-8 but other characters take multiple. If the other characters must take up more space, why not just stick to using multiple 1-byte characters?
- Scratch is typically not case-sensitive and there are many characters that Scratch will treat as identical. Costume names are case sensitive so the encoder/decoder uses costumes for each character which is unwieldy with the addition of more characters. 
- There is an increased risk that these other characters will not be supported, limiting the number of places this format can be used.


## Escape characters
Due to the format's use of characters such as the backslash and double quotes, it is affected by special purposes of characters that may require [escaping](https://en.wikipedia.org/wiki/Escape_character) to remain represented as text. This may mean the file size is increased slightly. Assuming all characters are evenly used 


## Lossy Compression
This is not part of the spec. It is possible to implement a form of lossy compression through the use of operations that are within tolerance to the target colour. This allows smaller operations to be used more frequently thus reducing the file size. The result looks similar to colour quantisation and this basic implementation will ruin gradients. Better methods could involve storing some sort of accumulated error and adjusting the threshold with it.