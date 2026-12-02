<div align="center">

<img src=".github/banner.svg" width="100%" alt="Robot System Basics: encrypted robot command channel over TCP and binary packet decoding" />

<img src="https://img.shields.io/badge/python-3.x-0D1219?style=flat-square&logo=python&logoColor=00FF9C&labelColor=080B10" alt="Python" />
<img src="https://img.shields.io/badge/crypto-Fernet_(AES--128_+_HMAC)-0D1219?style=flat-square&labelColor=080B10" alt="Fernet" />
<img src="https://img.shields.io/badge/transport-TCP_sockets-0D1219?style=flat-square&labelColor=080B10" alt="TCP sockets" />

</div>

## Overview

Two building blocks of robot communication, kept deliberately small:

1. **An encrypted command channel.** A control client sends a command to a "robot" server over TCP. Both directions are encrypted and authenticated with a shared Fernet key (AES-128-CBC + HMAC-SHA256), so a tampered or forged packet fails decryption instead of being executed.
2. **Binary packet decoding.** Sensor packets arrive as raw bytes, and `struct` turns them into numbers with an explicit byte order.

```mermaid
sequenceDiagram
    participant C as control_client.py
    participant R as robot_server.py (localhost:9999)
    Note over C,R: both load the same secret.key (generate_key.py)
    C->>R: Fernet.encrypt("MOVE_FORWARD")
    R->>R: decrypt + verify HMAC → dispatch MOVE_FORWARD / STOP
    R->>C: Fernet.encrypt("ACK")
    C->>C: decrypt → "ACK"
```

| File | Purpose |
|---|---|
| `generate_key.py` | Creates a fresh Fernet key in `secret.key` |
| `robot_server.py` | Listens on `localhost:9999`, decrypts one command, replies with an encrypted `ACK` and acts on `MOVE_FORWARD` / `STOP` |
| `control_client.py` | Encrypts and sends `MOVE_FORWARD`, then decrypts the reply |
| `endianness_demo.py` | Decodes `b"\x78\x56\x34\x12"` as a little-endian `uint32` (`<I`) to 305419896 (`0x12345678`) |

## Run it

```bash
git clone https://github.com/Niranjan20061907/robot_system_basics.git
cd robot_system_basics
pip install cryptography

python generate_key.py          # creates your own secret.key
python robot_server.py          # terminal 1
python control_client.py        # terminal 2
```

Output:

```text
# server                                   # client
Robot waiting for command...               Robot response: ACK
Connected from: ('127.0.0.1', 54551)
Decrypted command received: MOVE_FORWARD
Robot moving forward
```

## Security notes

- **Generate your own key.** A key committed to a repository is public and offers no secrecy, so treat any checked-in key as a demo value.
- Fernet provides confidentiality and integrity, but not replay protection. A captured ciphertext can be resent. Real systems add a nonce or sequence number with a freshness window (Fernet's `decrypt(token, ttl=...)` helps), plus mutual authentication.

---

<div align="center"><sub><code>01 // SECURITY ENGINEERING</code> · part of <a href="https://github.com/Niranjan20061907">Niranjan K's portfolio</a></sub></div>
