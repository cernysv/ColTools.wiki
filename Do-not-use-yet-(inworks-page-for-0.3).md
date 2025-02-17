# ColTools 0.3 documentation  
## Generators
### RandomColor(string colorMin, string colorMax, string mode)  
#### Parameters  
colorMin: The starting color for the color range.  
colorMax: The ending color for the color range.  
mode: The color mode (can be hex, rgb, hsl, cmyk, hsv).  
#### Return value  
The function returns a string representing a random color within the specified range in the specified mode.  
If an invalid mode or color format is provided, it returns error codes:  
"E7" for an invalid color format or range.  
"B2" for an invalid range (e.g., colorMin > colorMax).  
"F8" for an unsupported color mode.  
#### Modes  
hex: Generates a color within the specified HEX range (e.g., #RRGGBB format).  
rgb: Generates a color within the specified RGB range (e.g., rgb(r, g, b) format).  
hsl: Generates a color within the specified HSL range (e.g., hsl(h, s, l) format).  
cmyk: Generates a color within the specified CMYK range (e.g., cmyk(c, m, y, k) format).  
hsv: Generates a color within the specified HSV range (e.g., hsv(h, s, v) format).  
#### Usage example  
`string color = Generators.RandomColor("#000000", "#ffffff", "hex");`  
### MultipleRandomColors(string colorMin, string colorMax, string mode, int colorCount)  
#### Parameters  
colorMin: The starting color for the color range.  
colorMax: The ending color for the color range.  
mode: The color mode (can be hex, rgb, hsl, cmyk, hsv).  
colorCount: The amount of colors to generate.  
#### Return value  
The function returns a string[] representing random colors within the specified range in the specified mode.  
If an invalid mode or color format is provided, it returns error codes:  
"E7" for an invalid color format or range.  
"B2" for an invalid range (colorMin > colorMax).  
"F8" for an unsupported color mode.  
#### Modes  
hex: Generates a color within the specified HEX range (e.g., #RRGGBB format).  
rgb: Generates a color within the specified RGB range (e.g., rgb(r, g, b) format).  
hsl: Generates a color within the specified HSL range (e.g., hsl(h, s, l) format).  
cmyk: Generates a color within the specified CMYK range (e.g., cmyk(c, m, y, k) format).  
hsv: Generates a color within the specified HSV range (e.g., hsv(h, s, v) format).  
#### Usage example  
`string[] colors = Generators.MultipleRandomColor("#000000", "#ffffff", "hex", 4);`  
## Converters  
### HexToHsl(string hexColor)  
#### Parameters  
hexColor: The HEX color for converting to HSL.  
#### Return value  
The function returns a string representing the converted color.  
#### Input format 
#000000  
#### Usage example  
`string color = Converters.HexToHsl("#000000");`  
### HslToHex(string hslColor)  
#### Parameters  
hslColor: The HSL color for converting to HEX;  
#### Return value  
The function returns a string representing the converted color.  
#### Input format  
hsl(h, s, l)  
#### Usage example  
`string color = Converters.HslToHex("hsl(0, 0, 0)");`  
### HexToRgb(string hexColor)  
#### Parameters  
hexColor: The HEX color for converting to RGB.  
#### Return value  
The function returns a string representing the converted color.  
#### Input format  
#000000  
#### Usage example  
`string color = Converters.HexToRgb("#000000");`  
### RgbToHex(string rgbColor)  
#### Parameters  
rgbColor: The RGB color for converting to HEX.  
#### Return value  
The function returns a string representing the converted color.  
#### Input format  
rgb(255, 255, 255)  
#### Usage example  
`string color = Converters.RgbToHex("rgb(255, 255, 255)");`  
### RgbToHsl(string rgbColor)  
#### Parameters  
rgbColor: The RGB color for converting to HSL.  
#### Return value  
The function returns a string representing the converted color.  
#### Input format  
rgb(255, 255, 255)  
#### Usage example  
`string color = Converters.RgbToHsl("rgb(255, 255, 255)");`  
### HslToRgb(string hslColor)  
#### Parameters  
hslColor: The HSL color for converting to HSL.  
#### Return value  
The function returns a string representing the converted color.  
#### Input format  
hsl(0, 0, 0)  
#### Usage example  
`string color = Converters.HslToRgb("hsl(0, 0, 0)");`  
## Other  
### InvertColor(string color, string mode)  
#### Parameters  
color: The color to invert.  
mode: The color mode (can be hex, rgb, hsl).  
#### Return value  
The function returns a string representing the inverted color.  
If an invalid color mode is provided, the return value is "F8".  
#### Modes  
hex: Inverts a color in the HEX format (e.g., #RRGGBB format).  
rgb: Inverts a color in the RGB format (e.g., rgb(r, g, b) format).  
hsl: Inverts a color in the HSL format (e.g., hsl(h, s, l) format).  
#### Usage example  
`string color = Other.InvertColor("#000000", "hex");`  
### GetColorShade(string color, string mode)  
#### Parameters  
color: The color to get the shade of.  
mode: The color mode (can be hex, rgb).  
#### Return value  
The function returns a string representing the shade of the provided color.  
Possible values are: "red", "green", "blue", "grayscale" (if not recognized).  
If an invalid mode or color is provided, it returns error codes:   
"F8" for an unsupported color mode.  
"A3" for an invalid color (component > 255 | component < 0).  
#### Modes  
hex: Checks for the shade in the HEX format (e.g., #RRGGBB format).  
rgb: Checks for the shade in the RGB format (e.g., rgb(r, g, b) format).  
#### Usage example  
`string color = Other.GetColorShade("#000000", "hex");`  