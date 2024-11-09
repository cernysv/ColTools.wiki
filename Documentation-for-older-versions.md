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