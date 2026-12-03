# ASCII-MD5-Magic
Hash collision examples, research, interesting finds.

70-Byte ASCII MD5 Collision

The 70-byte examples are the shortest in the current collection.

71-Byte ASCII MD5 Collision

The 71-byte examples are the second shortest in this collection.

Four different 71-byte printable ASCII strings, one and 5 bits apart, with the same MD5 hash.

There are 70 examples up to 125 bytes in length in this release.

Why this is interesting

Marc Stevens’ (https://github.com/cr-marcstevens/hashclash) previously documented alphanumeric MD5 collision is 72 bytes long. These examples reduce that to 71 bytes by allowing printable ASCII punctuation.

Both strings are human-readable ASCII. There are no binary characters, null bytes, control characters, or encoding tricks.

The only difference between the two strings is an A and an E. That’s a single flipped bit (0x41 vs. 0x45).

Properties

* 71 bytes per string
* Printable ASCII only
* One byte difference
* One bit difference
* Identical 128-bit MD5 digest
* Standard, unmodified MD5

What this demonstrates

A complete MD5 collision can occur between two printable ASCII strings only 71 bytes long, with the smallest possible difference between two distinct messages.

Verification

Hash the supplied plaintexts as raw ASCII without adding a newline or trailing whitespace.

Both should produce the same MD5 digest.
