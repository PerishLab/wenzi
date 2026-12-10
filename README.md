# Wenzi

`perish/wenzi` is a Simplex Lemma for deterministic, pure-memory binary and structured data codecs. Pass byte slices and supply writable buffers for results and scratch space where required.

| Module | Operations |
| --- | --- |
| `wenzi.order` | Read and write 1-, 2-, 4-, and 8-byte integers in little-endian or network order. |
| `wenzi.compact` | Encode and decode unsigned and signed LEB128, ZigZag, and QUIC variable-length integers. |
| `wenzi.hex` | Encode lowercase hexadecimal and decode either case. |
| `wenzi.base` | Encode and decode standard Base64 and padded or unpadded Base64URL. |
| `wenzi.json` | Scan JSON, parse into caller-provided storage, query values, and render with keys sorted by UTF-8 bytes. |
| `wenzi.toml` | Parse, query, and render the configuration subset used by Simplex and Plumb manifests. |
| `wenzi.archive` | Pack and unpack deterministic POSIX ustar archives of regular files. |
| `wenzi.deflate` | Compress and decompress raw DEFLATE and zlib frames. Compute Adler-32 and IEEE CRC-32. |

## DEFLATE and zlib

Use `wenzi.deflate.deflate.compress(input, out)` for raw DEFLATE or `wenzi.deflate.frame.compress(input, out)` for a zlib frame. Both return `Option.some(bytes)` with the length written, or `Option.none` if the destination is too small. Compression uses a fixed Huffman block and a bounded LZ77 hash table. Incompressible input can produce larger output.

Pass exactly the encoded slice and an explicit output byte quota to `wenzi.deflate.inflate.decompress(input, out, limit)` or `wenzi.deflate.frame.decompress(input, out, limit)`. The decoder accepts stored, fixed Huffman, and dynamic Huffman blocks. It checks the smaller of the quota and the destination capacity, and returns `Option.none` when either bound would be exceeded, the stream is invalid, or zlib header or checksum validation fails. A failed call may have written a prefix within the applicable bound. Use the output only after a successful result.

`wenzi.deflate.check.adler(bytes)` and `wenzi.deflate.check.crc(bytes)` compute checksums over a byte slice.

Formats are specified in [RFC 1951](https://www.rfc-editor.org/rfc/rfc1951) and [RFC 1950](https://www.rfc-editor.org/rfc/rfc1950).
