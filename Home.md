# Icon Extractor
## Overview
Icon Extractor is a library that allows you to extract icons from various file types using Shell32.dll. It provides a simple and convenient way to retrieve icons and resize them to different dimensions.
## Features
- Extract icons from files using Shell32.dll
- Resize icons to different dimensions
- Support for various file formats
- Easy-to-use API
## Installation
To use Icon Extractor in your project, you can follow these steps:
1. Clone the repository: `git clone https://github.com/korayustundag/IconExtractor.git`
2. Build the solution in Visual Studio
3. Reference the `libIconExtractor.dll` in your project
4. Start using the library in your code
## Usage
Here's an example of how to use Icon Extractor to extract and resize icons:
```csharp
using libIconExtractor;

// Create an instance of ShellIconExtractor
using (ShellIconExtractor iconExtractor = new ShellIconExtractor("file.ico", 0))
{
    // Get the icon in different sizes
    Icon icon16x16 = iconExtractor.GetIcon(16);
    Icon icon32x32 = iconExtractor.GetIcon(32);
    Icon icon64x64 = iconExtractor.GetIcon(64);
    Icon icon128x128 = iconExtractor.GetIcon(128);

    // Use the icons in your application
    // ...
}
```
For more information, refer to the [Documentation](https://github.com/korayustundag/IconExtractor/wiki/Documentation).