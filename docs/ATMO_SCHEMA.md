# AtmoSchema v0 — Detailed Specification

Version: 0
Last updated: 2025-12-31

Purpose
-------
AtmoSchema is the canonical binary on-wire and on-disk format for AtmoCore. It is designed for:
- Extremely compact representation (target: ~1/10 JSON size for common payloads)
- Zero-copy friendly layout for Rust and AI frameworks
- Extensibility and forward/backward compatibility
- Efficient streaming over unreliable/low-latency transports (QUIC)

Goals for v0
-----------
- Define a clear, minimal, and extensible top-level message envelope.
- Provide primitives for scalar fields, geospatial grids, tensors, metadata, and attachments (images/arrays).
- Specify alignment, endianness, framing, and basic integrity checks.
- Provide recommended Rust types and simple serialization rules.

High-level overview
-------------------
An AtmoSchema payload is a sequence of one or more AtmoRecords. Each AtmoRecord is self-describing and contains:

1. Fixed-size Header (magic + version + flags)
2. Envelope (length-prefixed) describing the record type(s)
3. One or more Section Blocks (typed, length-prefixed)
4. Optional CRC32 checksum (configurable)

This layout enables streaming playback: a receiver can parse the header, read the envelope, and then read/skip sections as needed.

Byte order, alignment, and packing
---------------------------------
- Endianness: All multi-byte integer and floating point values are encoded in little-endian for v0.
- Alignment: Sections are aligned on 8-byte boundaries where needed to allow direct memory-mapped access for 64-bit floats and pointers in zero-copy contexts. Padding bytes MUST be zero.
- No implicit padding in packed structures: all variable-length data is explicitly length-prefixed.

Record header (fixed-size)
--------------------------
Layout (all fields little-endian):

- Magic: 4 bytes = `0x41 0x54 0x4D 0x4F` (ASCII "ATMO")
- Version: 1 byte (major version; minor/patch in envelope metadata)
- Flags: 1 byte (bitmask, reserved bits for future use)
- Header length: 2 bytes (little-endian u16) — total header length including this fixed header and envelope length field
- Envelope length: 4 bytes (u32) — length of the envelope that follows

Total fixed header size = 12 bytes.

Envelope (self-describing metadata)
----------------------------------
The Envelope is a compact key-value map encoded as a sequence of entries:

- Entry count: u16
For each entry:
- Key length: u8
- Key bytes: ASCII/UTF-8 (no nulls)
- Value type: u8 (enum: 0=string,1=u64,2=i64,3=f64,4=bytes)
- Value length: u32
- Value bytes

Required envelope keys for v0:
- `record_type` (string): one of `grid`, `tensor`, `metadata`, `composite`, `image`.
- `schema_version` (string): semantic version (e.g., `0.1`)
- `timestamp` (u64, optional as Unix nanos): producer timestamp

Sections (typed blocks)
------------------------
After the envelope, the payload contains a sequence of Sections. Each Section has:

- Section Type: u8 (enum)
- Section Flags: u8
- Reserved: u16
- Section Length: u64 (length of the payload that follows)
- Section Payload: bytes

Section types (initial set):
- 0x01 — `ScalarBlock`: named scalar values
- 0x02 — `GeoGrid`: multi-dimensional gridded field
- 0x03 — `TensorBlock`: generic tensor with dims and dtype
- 0x04 — `ImageBlock`: image data (e.g., satellite tiles, encoded formats)
- 0x05 — `Metadata`: free-form key/value pairs (JSON optional)
- 0xFE — `Composite`: contains nested section sequences

ScalarBlock
-----------
Purpose: carry small numbers or booleans (e.g., station obs).

Payload layout:
- Entry count: u16
For each entry:
- Name length: u8
- Name bytes: UTF-8
- Type: u8 (enum in {u8,u16,u32,u64,i8,i16,i32,i64,f32,f64,bool})
- Value: fixed-size according to type (little-endian)

GeoGrid (important for weather data)
-----------------------------------
Purpose: efficiently describe rectilinear grids (latitude × longitude × optional vertical × time).

GeoGrid header fields:
- Grid UUID: 16 bytes (optional producer-supplied id)
- CRS: string length + string (e.g., `EPSG:4326`) or short enum
- Origin (lat, lon, alt): f64,f64,f64
- Resolution (deg or meters): f64,f64,f64
- Dimensions: u32 for each axis (n_lat, n_lon, n_vert?, n_time?) — number of cells
- Data type: u8 (e.g., f32=1, f64=2, i16=3)
- Compression: u8 (0=none,1=zstd,2=snappy) — if compressed, the Section Payload contains compressed bytes and the decompressed length must be stated.

Data layout:
- If uncompressed: raw row-major contiguous array in axis order [time][vert][lat][lon] using the declared dtype.
- For f32/f64: IEEE 754 binary format little-endian.

TensorBlock
-----------
Purpose: general multi-dimensional tensors for e.g., radar cubes or ML features.

Payload:
- Dims: u8 (number of dimensions)
- Shape: sequence of u64 (one per dim)
- DType: u8 (enum matching scalar types)
- Memory layout flag: u8 (0=row-major,1=col-major)
- Data bytes: contiguous buffer matching dtype and shape (optionally compressed)

ImageBlock
----------
Purpose: satellite imagery, radar tiles. Accepts raw raster bytes or well-known encodings (PNG, JPEG2000, etc.)

Payload:
- MIME type length + MIME type string (e.g., `image/png`, `image/jp2`)
- Width: u32
- Height: u32
- Channels: u8 (1=gray,3=RGB,4=RGBA)
- Encoding: u8 (0=raw,1=encoded)
- Data length: u64
- Data bytes

Metadata section
----------------
Arbitrary key-value map. For compactness, applications may use binary key-values; otherwise JSON text is permitted.

Framing for streaming transport
------------------------------
When streaming over QUIC (AtmoStream) or other transports, each AtmoRecord is sent as a single framed message. Framing rules:

- Prefix each AtmoRecord with a 4-byte length (u32, little-endian) — total bytes of the record following the length field.
- Consumer reads length, then reads that many bytes to parse a full record.

Integrity and optional authentication
-------------------------------------
- Per-record CRC32 (optional): if the flags field sets the CRC bit, the final 4 bytes of the record are a CRC32 of everything before it.
- For secure transport, use QUIC/TLS and application-level signing if needed. AtmoSchema does not mandate auth at the schema level.

Extensibility and backward compatibility
----------------------------------------
- All top-level records carry `version` and `schema_version` metadata.
- Unknown section types MUST be ignored by receivers (skip using Section Length).
- New optional envelope keys may be added; unknown keys are ignored.

Serialization rules and zero-copy guidance
-----------------------------------------
- Strings: UTF-8 with explicit length; not null-terminated.
- Numeric primitives: little-endian fixed-size encodings.
- For zero-copy reads in Rust, align Section Payloads to 8 bytes and use `bytemuck`/`zerocopy` or `aligned` wrappers. Producers should pad sections to alignment boundaries if the producer intends memory-mapped consumers.
- Avoid pointers or offsets that are not relative. If relative pointers are used in future versions, they MUST be 64-bit offsets from the start of the Section payload.

Compression
-----------
- Compression is per-section. The Section Flags indicate compression algorithm.
- For v0, prefer `zstd` for best compression/CPU tradeoff; provide `none` as default.

Error handling
--------------
- A receiver that encounters a corrupt section SHOULD discard that section and continue parsing subsequent sections if the transport allows; otherwise, close the connection with an application-level error code.

Example: simple grid record (pseudocode)
---------------------------------------
Header:
- Magic: `ATMO`
- Version: 0
- Flags: 0x00
- Header length: 12
- Envelope length: N

Envelope entries:
- `record_type` -> "grid"
- `schema_version` -> "0.1"
- `timestamp` -> u64

Sections:
- Section 0: GeoGrid (uncompressed f32, dims 180x360, single time)

Recommended Rust API (conceptual)
---------------------------------
pub struct AtmoRecord {
    pub header: Header,
    pub envelope: Envelope,
    pub sections: Vec<Section>,
}

pub enum SectionPayload {
    Scalar(ScalarBlock),
    GeoGrid(GeoGrid),
    Tensor(TensorBlock),
    Image(ImageBlock),
    Metadata(serde_json::Value),
    Raw(Vec<u8>),
}

Design notes and rationale
--------------------------
- Use of a small fixed header plus a flexible envelope keeps record parsing cheap while enabling expressive metadata.
- Section-based design lets receivers skip heavy payloads they don't need (e.g., skip images when only scalars are required).
- Little-endian chosen for wide compatibility with typical x86/x64 producers/consumers; explicit endianness avoids ambiguity.

Testing and validation
----------------------
- Provide example files for each Section type.
- Unit tests: round-trip serialization/deserialization for all primitives, alignment tests for zero-copy use, streaming parse tests with partial reads and concatenated records.

Migration path and versioning
-----------------------------
- v0.x are experimental; use `schema_version` to indicate breaking changes.
- For v1, consider adding optional Rabin or SHA-256 checksums, signed metadata, and stronger compression profiles.

Appendix: enum mappings (v0)
---------------------------
- DType enum:
  - 1 = f32
  - 2 = f64
  - 3 = i16
  - 4 = i32
  - 5 = i64
  - 6 = u8
  - 7 = u16
  - 8 = u32

- Section type enum:
  - 0x01 = ScalarBlock
  - 0x02 = GeoGrid
  - 0x03 = TensorBlock
  - 0x04 = ImageBlock
  - 0x05 = Metadata
  - 0xFE = Composite

Implementation checklist for `atmocore-rs` crate
-----------------------------------------------
- Define Rust types mirroring the spec.
- Implement a streaming parser that accepts a byte source and yields `AtmoRecord` instances.
- Implement safe zero-copy views for `GeoGrid` and `TensorBlock` using `zerocopy`/`bytemuck` where possible.
- Provide serde-friendly conversion helpers for JSON <-> AtmoSchema for developer tooling and debugging.

Open questions for v0->v1
------------------------
- Should endianness be selectable in envelope? (tradeoff: complexity vs flexibility)
- Add per-section encryption or authenticated encryption for sensitive telemetry?
- Consider more advanced tiling/level-of-detail hints for satellite imagery.

References and notes
--------------------
- Keep the spec minimal for v0; add extensions as optional sections.
- Example implementations should prioritize clarity and correctness over micro-optimizations.

File: docs/ATMO_SCHEMA.md
