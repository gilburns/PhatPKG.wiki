# Welcome to PhatPKG

**PhatPKG** is a macOS utility that creates universal installer packages from separate ARM64 (Apple Silicon) and Intel x86_64 applications. Instead of distributing two different installers, you can create one "phat" package that automatically installs the correct version based on the user's Mac architecture.

![PhatPKG Logo](images/phatpkg-logo.png)

## What PhatPKG Does

PhatPKG takes two versions of your Mac app:
- **ARM64 version** (for Apple Silicon Macs: M1, M2, M3, etc.)
- **Intel x86_64 version** (for Intel-based Macs)

And creates a single universal installer package (`.pkg`) that:
- ✅ Automatically detects the user's Mac architecture
- ✅ Installs the appropriate version for their system
- ✅ Provides a professional installation experience
- ✅ Works with all standard macOS installer workflows

## Supported Input Formats

PhatPKG can work with multiple input formats:

### Local Files
- **Application bundles** (`.app`)
- **ZIP archives** (`.zip`)
- **Tar bzip2 archives** (`.tar.bz2`, `.tbz`)
- **Bzip2 files** (`.bz2`)
- **Disk images** (`.dmg`)

### Remote Files
- **HTTPS URLs** pointing to any of the above formats
- Perfect for automating builds with GitHub releases or other download sources

## Two Ways to Use PhatPKG

### 🖱️ GUI Application
Perfect for occasional use and visual feedback. Simply drag and drop or browse to your files, set an output location, and click "Make it Phat!"

[**→ GUI Guide**](GUI-Guide)

### ⌨️ Command Line Tool
Ideal for automation, CI/CD pipelines, and power users who prefer the terminal.

[**→ CLI Guide**](CLI-Guide)

## Requirements

- **macOS 13.5** or later
- **Administrator privileges** for package installation testing
- **Xcode Command Line Tools** (automatically installed when needed)

## Getting Started

1. **Download PhatPKG** from the [Releases](https://github.com/gilburns/PhatPKG/releases) page
2. **Install the app** by dragging it to your Applications folder
3. **Choose your workflow**: GUI for simplicity, CLI for automation
4. **Create your first universal package** in minutes!

## Example Workflow

![Workflow Diagram](images/phatpkg-workflow.png)

1. **Prepare** your ARM64 and Intel versions of your app
2. **Launch** PhatPKG (GUI) or run `phatpkg` (CLI)
3. **Select** your input files (local files or URLs)
4. **Choose** output location
5. **Create** your universal package
6. **Distribute** the single `.pkg` file to your users

## Need Help?

- **[GUI Guide](GUI-Guide)** - Step-by-step GUI instructions
- **[CLI Guide](CLI-Guide)** - Command-line reference and examples  
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Issues](https://github.com/gilburns/PhatPKG/issues)** - Report bugs or request features

---

*PhatPKG makes universal macOS app distribution simple and professional.*