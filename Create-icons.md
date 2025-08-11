from base icons (512x512) 


basic icons (rename 256 into 128x128@2x)
```bash
for size in 32 128 256; do magick icon.png -resize ${size}x${size} ${size}x${size}.png; done 
```
square icons (rename 50x50 into StoreLogo)
```bash
for size in 30 44 71 89 107 142 150 284 310 50; do magick icon.png -resize ${size}x${size} Square${size}x${size}Logo.png; done 
```
mac icons
```bash
magick icon.png icon.icns
```
windows icons
```bash
magick icon.png  -resize 256x256 icon.ico
```


script to automate 

```bash

#!/bin/bash
# Icon Generator Script
# Generates all required icon sizes from a 512x512 base icon

# Check if input file exists
if [ ! -f "icon.png" ]; then
    echo "Error: icon.png not found in current directory"
    echo "Please make sure you have a 512x512 icon.png file"
    exit 1
fi

# Check if magick is installed
if ! command -v magick &> /dev/null; then
    echo "Error: ImageMagick (magick command) is not installed"
    echo "Please install ImageMagick first"
    exit 1
fi

echo "Checking icon format..."

# Check if icon.png is already in RGBA format
COLOR_TYPE=$(identify -verbose icon.png | grep "Colorspace\|Channel" | head -1)
HAS_ALPHA=$(identify -verbose icon.png | grep -c "Alpha")
BIT_DEPTH=$(identify -verbose icon.png | grep "Depth:" | awk '{print $2}')

echo "Current icon specs: $(identify icon.png)"

# Convert to 8-bit RGBA if needed
NEEDS_CONVERSION=false

if [ "$HAS_ALPHA" -eq 0 ]; then
    echo "⚠ Icon missing alpha channel"
    NEEDS_CONVERSION=true
fi

if [ "$BIT_DEPTH" != "8" ]; then
    echo "⚠ Icon is ${BIT_DEPTH}-bit, need 8-bit"
    NEEDS_CONVERSION=true
fi

if [ "$NEEDS_CONVERSION" = true ]; then
    echo "Converting icon.png to 8-bit RGBA format..."
    magick icon.png -depth 8 -alpha set -define png:color-type=6 icon_temp.png
    mv icon_temp.png icon.png
    echo "✓ Icon converted to 8-bit RGBA format"
    echo "New specs: $(identify icon.png)"
else
    echo "✓ Icon is already in correct 8-bit RGBA format"
fi

echo "Generating icons from icon.png..."

echo "Creating basic icons..."
# Basic icons (32, 128, 256 but rename 256 to 128x128@2x)
magick icon.png -depth 8 -alpha set -resize 32x32! 32x32.png
magick icon.png -depth 8 -alpha set -resize 128x128! 128x128.png
magick icon.png -depth 8 -alpha set -resize 256x256! 128x128@2x.png

echo "Creating square icons..."
# Square icons (rename 50x50 to StoreLogo)
for size in 30 44 71 89 107 142 150 284 310; do 
    magick icon.png -depth 8 -alpha set -resize ${size}x${size}! Square${size}x${size}Logo.png
done

# Special case: 50x50 becomes StoreLogo.png
magick icon.png -depth 8 -alpha set -resize 50x50! StoreLogo.png

echo "Creating Mac icons..."
# Mac icons
magick icon.png -depth 8 icon.icns

echo "Creating Windows icons..."
# Windows icons
magick icon.png -depth 8 -resize 256x256! icon.ico

echo ""
echo "Icon generation complete!"
echo "Generated files in src-tauri/icons/:"
ls -la
echo ""
echo "Summary:"
echo "- Basic icons: 32x32.png, 128x128.png, 128x128@2x.png"
echo "- Square icons: Square30x30Logo.png through Square310x310Logo.png, StoreLogo.png"
echo "- Mac icons: icon.icns"
echo "- Windows icons: icon.ico"
echo "- Original: icon.png (now in 8-bit RGBA format)"
echo ""
echo "All icons generated with 8-bit RGBA format for Tauri compatibility!"

```
