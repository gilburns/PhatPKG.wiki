# CLI Guide

This guide covers using PhatPKG's command-line interface for automation, CI/CD pipelines, and power users who prefer the terminal.

![CLI Terminal Screenshot](images/cli-terminal-example.png)

## Installation

The CLI tool is included with the PhatPKG application:

1. **Download** PhatPKG from [Releases](https://github.com/gilburns/PhatPKG/releases)
2. **Install** the app in your Applications folder
3. **Add to PATH** (optional, for easier access):
   ```bash
   echo 'export PATH="/Applications/PhatPKG.app/Contents/MacOS:$PATH"' >> ~/.zshrc
   source ~/.zshrc
   ```

## Basic Usage

```bash
phatpkg --arm64 <ARM64_SOURCE> --intel <INTEL_SOURCE> --output <OUTPUT_DIR>
```

### Required Arguments

- **`--arm64`** / **`-a`** - Path or URL to ARM64 (Apple Silicon) source
- **`--intel`** / **`-i`** - Path or URL to Intel x86_64 source  
- **`--output`** / **`-o`** - Directory where universal package will be saved

### Optional Arguments

- **`--verbose`** / **`-v`** - Show detailed logging during processing
- **`--help`** / **`-h`** - Display help information
- **`--version`** - Show PhatPKG version

## Examples

### Local Files

**Basic usage with local archives:**
```bash
phatpkg --arm64 MyApp-arm64.zip --intel MyApp-intel.zip --output ~/Desktop
```

**Using short flags:**
```bash
phatpkg -a MyApp-arm64.dmg -i MyApp-intel.dmg -o ~/Downloads
```

### Remote URLs

**GitHub releases:**
```bash
phatpkg \
  --arm64 https://github.com/user/myapp/releases/download/v1.0/MyApp-arm64.zip \
  --intel https://github.com/user/myapp/releases/download/v1.0/MyApp-intel.zip \
  --output ~/Desktop
```

**Direct download links:**
```bash
phatpkg \
  -a https://downloads.myapp.com/v2.1/MyApp-arm64.dmg \
  -i https://downloads.myapp.com/v2.1/MyApp-intel.dmg \
  -o ./dist
```

## Output Examples

### Normal Output
```
🎯 PhatPKG CLI v1.0.0
Creating universal macOS package...

📦 Processing ARM64 source...
📦 Processing Intel x86 source...
📦 Creating universal package...

✅ Successfully created universal package!
📁 Check your output directory: /Users/username/Desktop
```

### Verbose Output
```
🎯 PhatPKG CLI v1.0.0
Creating universal macOS package...

📦 Processing ARM64 source...
[PhatPKGCore] Starting extractAppDetails for: MyApp-arm64.zip
[PhatPKGCore] Extracting archive: MyApp-arm64.zip
[PhatPKGCore] Extracting ZIP file...
[PhatPKGCore] Getting app architecture...

📦 Processing Intel x86 source...
[PhatPKGCore] Starting extractAppDetails for: MyApp-intel.zip
[PhatPKGCore] Extracting archive: MyApp-intel.zip
[PhatPKGCore] Extracting ZIP file...
[PhatPKGCore] Getting app architecture...

📦 Creating universal package...
[PKGCreator] Cleaned up PKG temp directory

✅ Successfully created universal package!
📁 Check your output directory: /Users/username/Desktop
```

## Advanced Usage

### Path Expansion

The CLI supports common shell path expansions:

```bash
# Home directory
phatpkg -a ~/Downloads/MyApp-arm64.zip -i ~/Downloads/MyApp-intel.zip -o ~/Desktop

# Current directory
phatpkg -a ./MyApp-arm64.app -i ./MyApp-intel.app -o .

# Parent directory  
phatpkg -a ../builds/MyApp-arm64.dmg -i ../builds/MyApp-intel.dmg -o ../packages
```

### Automation Scripts

**Build script example:**
```bash
#!/bin/bash

# Set variables
APP_NAME="MyApp"
VERSION="1.0.0"
ARM64_URL="https://releases.example.com/v${VERSION}/${APP_NAME}-arm64.zip"
INTEL_URL="https://releases.example.com/v${VERSION}/${APP_NAME}-intel.zip"
OUTPUT_DIR="./dist"

# Create output directory
mkdir -p "$OUTPUT_DIR"

# Create universal package
echo "Creating universal package for $APP_NAME v$VERSION..."
phatpkg \
  --arm64 "$ARM64_URL" \
  --intel "$INTEL_URL" \
  --output "$OUTPUT_DIR" \
  --verbose

if [ $? -eq 0 ]; then
    echo "✅ Universal package created successfully!"
    ls -la "$OUTPUT_DIR"/*.pkg
else
    echo "❌ Failed to create universal package"
    exit 1
fi
```

### CI/CD Integration

**GitHub Actions example:**
```yaml
- name: Create Universal Package
  run: |
    phatpkg \
      --arm64 "https://github.com/${{ github.repository }}/releases/download/${{ github.ref_name }}/MyApp-arm64.zip" \
      --intel "https://github.com/${{ github.repository }}/releases/download/${{ github.ref_name }}/MyApp-intel.zip" \
      --output ./packages \
      --verbose
```

## Error Handling

### Common Error Messages

**Invalid input:**
```
❌ Error: ARM64 file does not contain arm64 architecture. Found: x86_64
```

**Version mismatch:**
```
❌ Error: App versions do not match. ARM64: 1.0.0, Intel: 1.0.1
```

**Bundle ID mismatch:**
```
❌ Error: App bundle IDs do not match. ARM64: com.example.myapp, Intel: com.example.otherapp
```

**Network error:**
```
❌ Error: Failed to download from https://example.com/app.zip: The operation couldn't be completed.
```

### Exit Codes

- **0** - Success
- **1** - General error (validation, processing, etc.)
- **64** - Command line usage error

### Debugging

Use **`--verbose`** to see detailed processing information:

```bash
phatpkg -a MyApp-arm64.zip -i MyApp-intel.zip -o ~/Desktop --verbose
```

This shows:
- Download progress
- Extraction details  
- Architecture detection
- Package creation steps
- Cleanup operations

## Supported Input Formats

### Local Files
- **`.app`** - Application bundles
- **`.zip`** - ZIP archives
- **`.tar.bz2`** / **`.tbz`** - Tar bzip2 archives  
- **`.bz2`** - Bzip2 files
- **`.dmg`** - Disk images

### Remote Files
- **HTTPS URLs** pointing to any supported format
- **Authentication** - Not currently supported (use public URLs)

## Tips for Power Users

### Shell Aliases
```bash
# Add to ~/.zshrc or ~/.bashrc
alias mkpkg='phatpkg'
alias phatpkg-verbose='phatpkg --verbose'
```

### Tab Completion
The CLI supports standard argument completion in most shells.

### Scripting Best Practices
```bash
# Check if files exist before processing
if [[ -f "$ARM64_FILE" && -f "$INTEL_FILE" ]]; then
    phatpkg -a "$ARM64_FILE" -i "$INTEL_FILE" -o "$OUTPUT_DIR"
fi

# Capture exit code for error handling
phatpkg -a "$ARM64_FILE" -i "$INTEL_FILE" -o "$OUTPUT_DIR"
EXIT_CODE=$?
if [ $EXIT_CODE -ne 0 ]; then
    echo "Package creation failed with exit code: $EXIT_CODE"
fi
```

Need help with automation? Check the [Troubleshooting](Troubleshooting) page or [file an issue](https://github.com/gilburns/PhatPKG/issues).

---

*The CLI makes PhatPKG perfect for automation and power users!*