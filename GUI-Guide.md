# GUI Guide

This guide walks you through using PhatPKG's graphical interface to create universal macOS installer packages.
![PhatPKG GUI Screenshot](images/gui-main-window.png)

## Getting Started

### 1. Launch PhatPKG
- Open **PhatPKG** from your Applications folder
- The main window will appear with three input fields

### 2. Understanding the Interface

![GUI Interface Breakdown](images/gui-interface-breakdown.png)

The PhatPKG window contains:
- **Apple Arm64 Source** - Your ARM64/Apple Silicon app
- **Intel x86_64 Source** - Your Intel-based app  
- **Output Location** - Where to save the universal package
- **Make it Phat** button - Creates your universal package
- **Progress indicator** - Shows current operation status

## Step-by-Step Instructions

### Step 1: Select ARM64 Source
![ARM64 Source Selection](images/gui-arm64-selection.png)

**Option A: Browse for Local Files**
1. Click the button next to "Apple Arm64 Source" field
2. Navigate to your ARM64 app file
3. Select your file (`.app`, `.zip`, `.dmg`, etc.)
4. The field also supports drag and drop of files.

**Option B: Paste a URL**
1. Click in the ARM64 source text field
2. Paste an HTTPS URL (e.g., `https://example.com/MyApp-arm64.zip`)
3. Press Enter or Tab

### Step 2: Select Intel x86_64 Source
![Intel Source Selection](images/gui-intel-selection.png)

**Option A: Browse for Local Files**
1. Click the button next to "Intel x86_64 Source" field
2. Navigate to your Intel app file
3. Select your file (same format as ARM64 version: .app .dmg, .zip, etc. )
4. The field also supports drag and drop of files.

**Option B: Paste a URL**
1. Click in the Intel source text field
2. Paste an HTTPS URL to your Intel version
3. Press Enter or Tab

### Step 3: Choose Output Location
![Output Location Selection](images/gui-output-selection.png)

1. Click the **📁** button next to "Output Location"
2. Choose where to save your universal package
3. Common locations:
   - **Desktop** - Easy to find
   - **Downloads** - Standard location
   - **Project folder** - Keep with source files

### Step 4: Create Universal Package
![Make it Phat Button](images/gui-make-it-phat.png)

1. Verify all three fields are filled
2. Click **"Make it Phat"** button
3. Watch the progress indicator and status messages
4. The new PKG file is saved to the destination folder with the name:
   AppName-Version-universal.pkg

## During Processing
![Processing Status](images/gui-processing.png)

While PhatPKG works, you'll see:
- **Spinning progress indicator**
- **Status messages** showing current operation:
  - "Processing ARM64 source..."
  - "Processing Intel x86 source..."
  - "Creating universal package..."
- **Disabled interface** - prevents interruption

## Success!
![Success Message](images/gui-success.png)

When complete, you'll see:
- **"Package created successfully!"** message
- **Re-enabled interface** for your next package
- **Universal .pkg file** in your chosen output location

## Input Format Examples

### Local Files
```
/Users/yourname/Desktop/MyApp-arm64.app
/Users/yourname/Downloads/MyApp-intel.zip
/Users/yourname/Projects/MyApp-arm64.dmg
```

### Remote URLs
```
https://github.com/user/repo/releases/download/v1.0/MyApp-arm64.zip
https://example.com/downloads/MyApp-intel.tar.bz2
https://releases.myapp.com/v2.1/MyApp-arm64.dmg
```

## Tips and Best Practices

### ✅ Do's
- **Use matching versions** - Ensure both ARM64 and Intel apps are the same version
- **Test your inputs** - Verify your files/URLs work before creating packages
- **Choose clear names** - Name your output location clearly
- **Keep originals** - PhatPKG won't modify your source files

### ❌ Don'ts
- **Don't mix versions** - ARM64 v1.0 + Intel v1.1 will be rejected
- **Don't use HTTP** - Only HTTPS URLs are supported for security
- **Don't interrupt** - Let the process complete once started
- **Don't use network drives** - Use local storage for best performance

## Keyboard Shortcuts

- **⌘+A** - Select ARM64 source file
- **⌘+I** - Select Intel source file  
- **⌘+O** - Choose output location
- **⌘+B** - Make it Phat (create package)

## Troubleshooting Quick Fixes

### "Build failed" Error
- Check that both files contain valid applications
- Ensure both apps have the same bundle ID and version
- Verify output directory has write permissions

### "File types must match" Error  
- Both local files must have the same extension (both `.zip`, both `.dmg`, etc.)
- This check is skipped when using URLs

### Button Won't Enable
- Ensure all three fields have content
- For URLs, check that they start with `https://`
- For local files, verify the paths exist

## Next Steps

Once you have your universal `.pkg` file:

1. **Test it** - Install on both ARM64 and Intel Macs
2. **Distribute it** - Share the single package with users
3. **Document it** - Let users know it works on both architectures

Need more help? Check the [Troubleshooting](Troubleshooting) page or [file an issue](https://github.com/gilburns/PhatPKG/issues).

---

*The GUI makes creating universal packages point-and-click simple!*