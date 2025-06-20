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