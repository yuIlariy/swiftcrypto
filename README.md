# SwiftCrypto

> Fast Cryptography Extension Library — Rust Implementation

SwiftCrypto is a high-performance cryptography library written in **Rust** as a Python extension (via [PyO3](https://pyo3.rs) + [maturin](https://maturin.rs)).
It implements the cryptographic algorithms required by Telegram's MTProto protocol:

- **`AES-256-IGE`** — used in [MTProto v2.0](https://core.telegram.org/mtproto)
- **`AES-256-CTR`** — used for [CDN encrypted files](https://core.telegram.org/cdn)
- **`kdf`** — key derivation function per MTProto 2.0 spec
- **`pack_message` / `unpack_message`** — combined KDF+AES-IGE in a single call

It is also a plain Rust crate, without Python:

```toml
[dependencies]
swiftcrypto = "1"
```

```rust
let packed = swiftcrypto::pack_message(&auth_key, &auth_key_id, &session_id, salt, msg_id, seq_no, &body);
let msg = swiftcrypto::unpack_message(&reply, &auth_key, &auth_key_id, &session_id, true)?;

swiftcrypto::ige256_encrypt(&mut data, &key, &iv)?;        // data.len() must be a multiple of 16
swiftcrypto::ctr256(&mut data, &key, &mut iv, &mut state); // encrypt and decrypt are the same

let mut stream = swiftcrypto::Ctr256::new(&key, &iv);       // same as ctr256, key expanded once
stream.apply_keystream(&mut data[..100]);
stream.apply_keystream(&mut data[100..]);

let (aes_key, aes_iv) = swiftcrypto::kdf(&auth_key, &msg_key, true);
```

AES uses the CPU's AES instructions when they are there (AES-NI on x86, the ARMv8 Cryptography Extensions on ARM), picked at runtime; no build flags needed.

## Features

- **Hardware AES** (AES-NI on x86, ARMv8 AES on ARM) via the `aes` crate's runtime CPU feature detection (`cpufeatures`)
- **Block-based CTR** — processes 16-byte blocks with `chunks_exact_mut`, not byte-by-byte, and encrypts keystream in parallel blocks
- **Batch CTR** — `ctr256_encrypt_batch` / `ctr256_decrypt_batch` process many buffers in one call with a single key expansion
- **Batch IGE** — `ige256_encrypt_batch` / `ige256_decrypt_batch` encrypt a whole batch of independent messages with one key expansion, pipelining them through the CPU's parallel AES units; output is identical to per-message calls
- **Proper state propagation** — IV and state bytearrays are mutated in-place, matching the reference implementations exactly
- **GIL released** for large buffers, so many clients can encrypt concurrently
- **Memory safe** — safe Rust except two small `unsafe` blocks that zero AES key schedules
- **Zero compiler warnings**

## Requirements

- Python 3.8 or higher
- Rust toolchain (for building from source; pre-built wheels available for most platforms)

## Installation

```bash
pip install swiftcrypto
```

Install from source:

```bash
pip install maturin
maturin develop --release
```

## Usage from Python

```python
import swiftcrypto

# AES-256-IGE (MTProto 2.0 message encryption)
ciphertext = swiftcrypto.ige256_encrypt(plaintext, key, iv)   # key: 32 bytes, iv: 32 bytes
plaintext  = swiftcrypto.ige256_decrypt(ciphertext, key, iv)

# AES-256-CTR (e.g. CDN file encryption); iv and state are updated in place
iv, state = bytearray(16), bytearray(1)
data = swiftcrypto.ctr256_encrypt(data, key, iv, state)

# MTProto 2.0 message packing (KDF + AES-IGE + msg_key in one call)
packed = swiftcrypto.pack_message(msg_id, seq_no, body, salt, session_id, auth_key, auth_key_id)
msg_id, seq_no, length, body, total_len = swiftcrypto.unpack_message(packed, session_id, auth_key, auth_key_id)

# Batch IGE: many independent messages in one flat buffer, one key expansion,
# pipelined through parallel AES units (identical to per-message calls)
import struct
sizes = [64, 128, 64]
flat = os.urandom(sum(sizes))  # the messages, concatenated
out = swiftcrypto.ige256_encrypt_batch(
    flat, bytearray(b"".join(struct.pack("<I", s) for s in sizes)), key, iv
)
```

## Running the tests

```bash
cargo test
maturin develop --release
python -m pytest tests/ -q
```

## Credits

SwiftCrypto is derived from [WarpCrypto](https://github.com/rjriajul/WarpCrypto) by Riajul and WarpCrypto contributors, which is originally based on [TgCrypto](https://github.com/delivrance/tgcrypto) by Dan. See [NOTICE](NOTICE).

## License

Apache License 2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
