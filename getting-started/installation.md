# Installation Guide

## Prerequisites
- Rust 1.70.0 or later
- Cargo (Rust's package manager)
- Internet connection for downloading dependencies

## Installation Methods

### From Source (Recommended)

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/harper.git
   cd harper
   ```

2. Build the project:
   ```bash
   cargo build --release
   ```

3. (Optional) Install globally:
   ```bash
   cargo install --path .
   ```

### Using Cargo

```bash
cargo install harper-ai
```

### Verifying Installation

Run the following command to verify the installation:

```bash
harper --version
```

## System Requirements

### Minimum Requirements
- 4GB RAM
- 1GB free disk space
- Stable internet connection

### Supported Platforms
- Linux (x86_64, aarch64)
- macOS (Intel, Apple Silicon)
- Windows (x86_64, WSL2 recommended)

## Updating

To update an existing installation:

```bash
cd /path/to/harper
git pull
cargo build --release
```

## Uninstallation

To remove Harper:

```bash
cargo uninstall harper
# Remove configuration files if needed
rm -rf ~/.config/harper
```
