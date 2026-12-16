# Wenzi

`perish/wenzi` is a Simplex Lemma for deterministic, pure-memory binary and structured data codecs. Pass byte slices and supply writable buffers for results and scratch space where required.

| Module | Operations |
| --- | --- |
| `wenzi.order` | Read and write 1-, 2-, 4-, and 8-byte integers in little-endian or network order. |
| `wenzi.compact` | Encode and decode unsigned and signed LEB128, ZigZag, and QUIC variable-length integers. |
| `wenzi.hex` | SIMD-accelerated lowercase hexadecimal encoding and case-insensitive decoding. |
| `wenzi.base` | SIMD-accelerated standard Base64 and padded or unpadded Base64URL encoding and decoding. |
| `wenzi.json` | SIMD-accelerated JSON scanning, caller-buffered Arena parsing with O(K log K) canonical key sorting, querying, and bulk-span rendering. |
| `wenzi.toml` | SIMD-accelerated parsing, O(K log K) table and key sorting, querying, and canonical rendering for Simplex and Plumb manifests. |
| `wenzi.archive` | Deterministic POSIX ustar packing with O(N log N) index-array ordering for up to 1,024 entries (constant-space streaming fallback beyond 1,024) and vectorized checksum and trailer validation. |
| `wenzi.deflate` | Compress and decompress raw DEFLATE, zlib, and gzip streams. Compute Adler-32 and IEEE CRC-32. |

## DEFLATE, zlib, and gzip

Use `wenzi.deflate.deflate.compress(input, out)` for raw DEFLATE, `wenzi.deflate.frame.compress(input, out)` for a zlib frame, or `wenzi.deflate.gzip.compress(input, out)` for a gzip member. Each returns `Option.some(bytes)` with the length written, or `Option.none` if the destination is too small. Compression combines an 8K LZ77 hash table, 64-bit match extension, bounded lazy matching, and optimal stored, fixed, or dynamic Huffman block selection.

Pass the encoded slice and an explicit output byte quota to `wenzi.deflate.inflate.decompress(input, out, limit)`, `wenzi.deflate.frame.decompress(input, out, limit)`, or `wenzi.deflate.gzip.decompress(input, out, limit)`. The decoder accepts stored, fixed Huffman, and dynamic Huffman blocks, including concatenated gzip members and optional gzip header fields. It enforces the smaller of the quota and the destination capacity, and returns `Option.none` when either bound would be exceeded, the stream is invalid, or header or checksum validation fails. A failed call may have written a prefix within the applicable bound. Use the output only after a successful result.

`wenzi.deflate.check.adler(bytes)` and `wenzi.deflate.check.crc(bytes)` compute checksums over a byte slice.

Formats are specified in [RFC 1951](https://www.rfc-editor.org/rfc/rfc1951), [RFC 1950](https://www.rfc-editor.org/rfc/rfc1950), and [RFC 1952](https://www.rfc-editor.org/rfc/rfc1952).
