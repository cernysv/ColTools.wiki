# Color formats
## hex: "#000000"  
## rgb: "rgb(0, 0, 0)" with ranges 0-255  
## cmyk: "cmyk(0.0, 0.0, 0.0, 0.0)" with ranges 0.0-1.0  
# Class `Generators`
## Method `RandomColor(string minimumColor, string maximumColor, string mode)`
Generates a random color in the specified range and mode.  
### Parameters
`minimumColor`: Minimum component of the generation range.  
`maximumColor`: Maximum component of the generation range.  
`mode`: Color format for input and output.  
### Usage
`string color = Generators.RandomColor("#000000", "#ffffff", "hex"); // Output: "#555555"`  
### Exceptions
When input parsing fails, an `InputParsingException` is thrown.  
When `minimumColor` is higher than `maximumColor`, a `GeneratorException` is thrown.  
## Method `RandomColors(string minimumColor, string maximumColor, string mode, int amount);
Generates a specified amount of colors in the specified range and mode.  
### Parameters
`minimumColor`: Minimum component of the generation range.  
`maximumColor`: Maximum component of the generation range.  
`mode`: Color format for input and output.  
### Usage
`string[] color = Generators.RandomColors("#000000", "#ffffff", "hex", 5); // Output: ["#555555", "#555555", "#555555", "#555555", "#555555"]`  
### Exceptions
When input parsing fails, an `InputParsingException` is thrown.  
When `minimumColor` is higher than `maximumColor`, a `GeneratorException` is thrown.  
# Class `Other`
## Method `ConvertColor(string color, string mode, string outputMode)`
Converts a color to the specified mode.  
### Parameters
`color`: Color to convert.  
`mode`: Color format for input.  
`outputMode`: Color format for output.  
### Usage
`string color = Other.ConvertColor("#000000", "hex", "rgb"); // Output: "rgb(0, 0, 0)"`  
### Exceptions
When input parsing fails, an `InputParsingException` is thrown.  
## Method `InvertColor(string color, string mode)`
Inverts a color in the specified mode.  
### Parameters
`color`: Color to invert.  
`mode`: Color format for input and output.  
### Usage
`string color = Other.InvertColor("#000000", "hex"); // Output: "#ffffff"`  
### Exceptions
When input parsing fails, an `InputParsingException` is thrown.  
## Method `ColorShade(string color, string mode)`
Returns the color shade of a color in the specified mode.  
Possible outputs are "red", "green", "blue" and "grayscale/unrecognized".  
### Parameters
`color`: Color to return the shade of.  
`mode`: Color format for input.
### Usage
`string color = Other.ColorShade("#FF0000", "hex"); // Output: "red"`  
### Exceptions
When input parsing fails, an `InputParsingException` is thrown.