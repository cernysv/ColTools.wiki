# ColTools 0.2 documentation
## Generators
### `RandomColor();`
String, generates a random color which is based on the specified range and mode (format).  
Usage:  
`string color = RandomColor(string colorMin, string colorMax, string mode);`  
colorMin is the minimum color, colorMax is the maximum color, mode is the color format.  
Formats below are the same for both input and output.  
Hex format: "#ffffff"  
Rgb format: "rgb(red, green, blue)"  
Hsl format: "hsl(hue, sat, light)"  
Cmyk format: "cmyk(cyan, magenta, yellow)"  
Hsv format: "hsv(hue, sat, value)"  
#### Errors (returned as string):  
E7 Invalid format  
B2 Component min bigger than max  
F8 Invalid mode  
#### Modes:  
hex, rgb, hsl, cmyk, hsv
### `MultipleRandomColors();`
String[], generates multiple random colors that are based on the specified range, amount and mode (format).  
Usage:  
`string[] colors = MultipleRandomColors(string colorMin, string colorMax, string mode, int colorCount);`  
colorMin is the minimum color, colorMax is the maximum color, mode is the color format, colorCount is the color amount.  
Input format: same as RandomColor()  
Output format: string[] array which contains colors in the same formats RandomColor() would output  
#### Errors: same as RandomColor() but outputted as the first component inside the array  
#### Modes: same as RandomColor()  
## Converters
### `HexToHsl();`
String, converts a hex color to an hsl color.  
Usage:  
`string hslColorConverted = HexToHsl(string hexColor);`  
hexColor is the hex color to convert to hsl.  
Input format: "#ffffff"  
Output format: "hsl(hue, sat, light)"
### `HslToHex();`
String, converts an hsl color to a hex color.  
Usage:  
`string hexColorConverted = HslToHex(string hslColor);`  
hslColor is the hsl color to convert to hex.  
Input format: "hsl(hue, sat, light)"  
Output format: "#ffffff"
### `HexToRgb();`
String, converts a hex color to an rgb color.  
Usage:  
`string rgbColorConverted = HexToRgb(string hexColor);`  
hexColor is the hex color to convert to rgb.  
Input format: "#ffffff"  
Output format: "rgb(red, green, blue)"
### `RgbToHex();`
String, converts a hex color to an rgb color.  
Usage:  
`string hexColorConverted = RgbToHex(string rgbColor);`  
rgbColor is the rgb color to convert to hex.  
Input format: "rgb(red, green, blue)"  
Output format: "#ffffff"
### `RgbToHsl();`
String, converts an rgb color to hsl.  
Usage:  
`string hslColorConverted = RgbToHsl(string rgbColor);`  
rgbColor is the rgb color to convert to hsl.  
Input format: "rgb(red, green, blue)"  
Output format: "hsl(hue, sat, light)"
### `HslToRgb();`
String, converts an hsl color to rgb.  
Usage:  
`string rgbColorConverted = HslToRgb(string hslColor);`  
hslColor is the color to convert to rgb.  
Input format: "hsl(hue, sat, light)"  
Output format: "rgb(red, green, blue)"
## Other
### `GetColorShade();`  
String, detects the shade of a hex color.  
> [!WARNING]
> The color isn't always detected, future versions should fix this.  
> This happens due to the check conditions checking for only some ranges and it doesn't have checks for colors that have two or more components bigger than 150, two or more components smaller than 150 etc.
Usage:  
`string hexColorShade = GetColorShade(string hexColor);`  
Input format: "#ffffff"
Possible output strings: "Red" "Green" "Blue"
#### Errors (returned as string):  
A3 Hex component out of range  
D6 Shade couldn't be determined  

# ColTools 0.1 Documentation
## Generators
### `RandomColor();`
String, generates a random HEX color which is based on specified ranges.  
Usage:  
`string color = RandomColor(string rR, string gR, string bR);`  
rR is a string containing the red range, gR is a string containing the green range, bR is a string containing the blue range. Ranges format is `"0-255"`.  
Output string:  
`"#ffffff"`

### `RandomColorPalette();`
String, generates multiple HEX colors that are based on specified ranges.  
Usage:  
`string colorPalette = RandomColorPalette(string rR, string gR, string bR, int cC);`  
rR is a string containing the red range, gR is a string containing the green range, bR is a string containing the blue range, cC is an int containing the color count. Ranges format is `"0-255"`.  
Output string:  
`"#ffffff,#ffffff,#ffffff"`

## Converters
### `HexToRgb();`
String, converts a HEX color to an RGB color.  
Usage:  
`string rgbConverteColor = HexToRgb(string hC);`  
hC is a string containing the HEX color.  
Output string:  
`"rgb(255, 255, 255)"`

### `RgbToHex();`
String, converts an RGB color to a HEX color.  
Usage:  
`string hexConvertedColor = RgbToHex(string rgbC);`  
rgbC is a string containing the RGB color. RGB format is `rgb(255, 255, 255)`.  
Output string:  
`"#ffffff"`

### `RgbToHsl();`
String, converts an RGB color to an HSL color.  
Usage:  
`string hslConvertedColor = RgbToHsl(string rgbC);`  
rgbC is a string containing the RGB color. RGB format is `rgb(255, 255, 255)`.  
Output string:  
`"hsl(0, 0, 100)"`

### `HslToRgb();`
String, converts an HSL color to an RGB color.  
Usage:  
`string rgbConvertedColor = HslToRgb(string hslC);`  
hslC is a string containing the HSL color. HSL format is `hsl(0, 0, 100)`.  
Output string:  
`"rgb(255, 255, 255)"`

## Shades
### `GetColorShade();`
> [!CAUTION]  
> This is NOT precise!  

String, gets the shade of a HEX color.  
Usage:  
`string colorShade = GetColorShade(string hC);`  
hC is a string containing the HEX color.  
> [!NOTE]
> If the shade isn't recognized, the return value is `"Color #ffffff doesn't match any shade"`.  

Possible output strings:
`"Light Gray"
"Dark Gray"
"Gray"
"Dark Red"
"Light Red"
"Red"
"Dark Green"
"Light Green"
"Green"
"Dark Blue"
"Light Blue"
"Blue"
"Dark Yellow"
"Light Yellow"
"Dark Cyan"
"Light Cyan"
"Dark Magenta"
"Light Magenta"
"Dark Orange"
"Black"
"White"
"Dark Brown"
"Light Brown"
"Dark Violet"
"Light Violet"`