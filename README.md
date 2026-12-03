# ASCII\-MD5\-Magic

Printable ASCII MD5 collisions, differential research, unusual hash properties, and reproducible mathematical examples.

## Overview

This repository contains **70 distinct, complete 128\-bit MD5 collision pairs**, ranging from **70 to 125 bytes** in length\.

All plaintexts consist exclusively of printable ASCII characters &#40;`0x20–0x7E`&#41;\. No binary characters, null bytes, control characters, or encoding tricks are required\.

Every collision pair differs in exactly one byte, at zero\-based offset 21, while producing an identical MD5 digest\.

## Collection Statistics

|Property                          |Value          |
|----------------------------------|--------------:|
|Unique collision pairs            |70             |
|Unique plaintexts                 |140            |
|Unique collision digests          |70             |
|Shortest collision                |70 bytes       |
|Longest collision                 |125 bytes      |
|Single-bit collision pairs        |33             |
|Two-bit collision pairs           |36             |
|Five-bit collision pairs          |1              |
|Differing bytes per pair          |1              |
|Differing byte offset (zero-based)|21             |
|Digest size                       |128 bits       |
|Algorithm                         |Standard MD5   |
|Character encoding                |Printable ASCII|

## Repository Contents

|File                                           |Description                                                   |
|-----------------------------------------------|--------------------------------------------------------------|
|<70BytesASCIIHashCollision.txt>                |70-byte, single-bit collision                                 |
|<71bytesASCIIhashcollision.txt>                |71-byte, single-bit collision                                 |
|<71bytesASCIIhashcollision2.txt>               |Additional 71-byte, single-bit collision                      |
|<71BytesASCIIhashcollision3.txt>               |71-byte, five-bit collision                                   |
|<71BytesASCIIhashcollision4.txt>               |71-byte, single-bit collision                                 |
|<ASCII-printable-collisions-collection-125.txt>|Collection of 66 collision pairs, ranging from 71 to 125 bytes|

The larger collection contains one pair also documented in an individual file\. This accounts for 71 total records and 70 unique collision pairs\.

## Shortest Collisions

The shortest collision currently documented in this repository consists of two 70\-byte printable ASCII strings differing by a single bit\.

Four additional collision pairs are documented at 71 bytes\.

|Length|Changed character|Changed bits|Common MD5 digest                 |
|-----:|-----------------|-----------:|----------------------------------|
|70    |S → W            |1           |`7fd5d0ffb7c4d427b8187917c29cc616`|
|71    |A → E            |1           |`e4ca1f0c441b72be6ee435fab77c1d03`|
|71    |A → E            |1           |`17b256443863a7a710ae87d6ec0b66c5`|
|71    |> → B            |5           |`f815da72ade34efc38929bb0a94cc505`|
|71    |# → ’            |1           |`5fdbd4002f3df9f6d3ba56491bf2c7ec`|

Each row represents a separate complete MD5 collision pair\.

**Important:** Both plaintexts in the 70\-byte collision end with a literal ASCII space &#40;`0x20`&#41;\. This space is part of the plaintext and must be preserved when verifying the digest\.

## Collision Length Distribution

|Plaintext length (bytes)|Unique collision pairs|
|-----------------------:|---------------------:|
|70                      |1                     |
|71                      |4                     |
|105                     |1                     |
|106                     |1                     |
|107                     |1                     |
|108                     |1                     |
|110                     |2                     |
|111                     |1                     |
|112                     |1                     |
|113                     |1                     |
|118                     |8                     |
|121                     |2                     |
|122                     |11                    |
|123                     |10                    |
|124                     |7                     |
|125                     |18                    |
|**Total**               |**70**                |

## Why This Is Interesting

Marc Stevens’ previously documented alphanumeric MD5 collision consists of two 72\-byte strings\. 

https://github.com/cr-marcstevens/hashclash

The examples in this repository reduce that length to 70 and 71 bytes by allowing the broader printable ASCII character set, including punctuation and spaces\.

The shortest examples demonstrate that complete MD5 digest equality can occur between distinct printable messages separated by the smallest possible nonzero Hamming distance: a single bit\.

These are complete MD5 collisions, not truncated digest matches, partial collisions, near\-collisions, or numeric type\-coercion magic hashes\.

The collection also demonstrates that changing only one byte does not necessarily mean changing only one bit\. The documented pairs exhibit Hamming distances of one, two, and five bits\.

## Verification

Hash each supplied plaintext as its exact sequence of ASCII bytes using a standard MD5 implementation\.
