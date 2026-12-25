<div align="center">
  <img src="assets/logo.png" alt="ferrisdrop logo" width="220" />
  <h1>ferrisdrop</h1>
  <p><strong>Blazing-fast local Wi-Fi file transfer & clipboard sync from your terminal.</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white" alt="Rust" />
    <img src="https://img.shields.io/badge/Tokio-Async-blue?style=flat" alt="Tokio" />
    <img src="https://img.shields.io/badge/License-MIT-green?style=flat" alt="MIT License" />
  </p>
</div>

---

## Why?

Ever finished editing a video on your laptop, only to upload it to Telegram, wait for it to process, and download it on your phone just to post it?

**ferrisdrop** cuts out the cloud. Run one command, scan the QR code in your terminal, and stream the full-quality file straight to your phone over local Wi-Fi. No app required on your phone, no file compression, no internet needed.

---

## Features

- **Zero-Compression Transfers** — Sends the exact original file over LAN at full Wi-Fi speed.
- **Instant QR Code** — Prints a scannable QR code directly in your terminal.
- **Constant Low RAM Usage** — Streams large files (2GB–10GB+) in 64KB chunks instead of loading them into memory.
- **No Mobile App Needed** — Works with any phone browser (Safari, Chrome, etc.) via standard HTTP headers.
- **One-Time Session Tokens** — Generates a random URL token per transfer so random devices on shared Wi-Fi can't guess your link.

---

## Quick Start

### Prerequisites
- [Rust & Cargo](https://rustup.rs/) (1.80+)
- Both devices connected to the same Wi-Fi network

### Build & Run
```bash
git clone [https://github.com/Sopanha9/ferrisdrop.git](https://github.com/Sopanha9/ferrisdrop.git)
cd ferrisdrop
cargo build --release
