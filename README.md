# @data/hex 🔢

> **Hex encoding and decoding for Zeta** — encode bytes to hex strings, decode hex strings to bytes.

Port of the Rust [`hex`](https://crates.io/crates/hex) crate (v0.4.3) to Zeta.

## Why hex matters for BSV

Bitcoin transactions are hex. Blocks are hex. Every raw byte string in the BSV world passes through hex encoding at some point. This crate makes that conversion fast, safe, and idiomatic in Zeta.

## API

```zeta
// Encode bytes to a lowercase hex string
pub fn encode(bytes: &[u8]) -> string

// Encode bytes to an uppercase hex string
pub fn encode_upper(bytes: &[u8]) -> string

// Encode bytes into a pre-allocated destination slice
pub fn encode_to_slice(bytes: &[u8], dst: &mut [u8]) -> Result

// Decode a hex string into bytes
pub fn decode(hex_str: &string) -> Result<[u8]>

// Decode a hex string into a pre-allocated destination slice
pub fn decode_to_slice(hex_str: &string, dst: &mut [u8]) -> Result
```

## Examples

```zeta
let hex_str = hex::encode(b"hello world")
// => "68656c6c6f20776f726c64"

let bytes = hex::decode("68656c6c6f")! 
// => [104, 101, 108, 108, 111]
```

## Usage

Add to your `zorb.toml`:

```toml
[dependencies]
"@data/hex" = "0.4.3"
```

## License

MIT — free for all use, including commercial and BSV infrastructure.

## Dark Factory Integration

`@data/hex` is a core dependency of **nour** — the Zeta BSV toolkit powering **Dark Factory**. Every transaction serialization, every script hash, every raw hex payload flows through this crate. We keep it lean, correct, and well-tested.
