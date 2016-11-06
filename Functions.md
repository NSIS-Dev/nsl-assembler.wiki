A very incomplete list of available functions

## AbortCalled()

Equivalent to [IfAbort]

```cpp
// IfAbort ...
AbortCalled()
```

## BrandingText()

Equivalent to [BrandingText]

```cpp
// BrandingText "text"
BrandingText("text");

// BrandingText /TRIMLEFT "text"
BrandingText("text", "LEFT");
```
## CopyFiles()

Equivalent to [CopyFiles]

```cpp
// CopyFiles "source" "dest"
CopyFiles("source", "dest");

// CopyFiles /SILENT "source" "dest"
CopyFiles("source", "dest", true);

// CopyFiles /SILENT /FILESONLY "source" "dest"
CopyFiles("source", "dest", true, true);

// CopyFiles /SILENT /FILESONLY "source" "dest" 99
CopyFiles("source", "dest", true, true, 99);
```

## CreateFont()

Equivalent to [CreateFont]

```cpp
// CreateFont $var "fontFace"
$var = CreateFont("fontFace")

// CreateFont $var "fontFace" height weight
$var = CreateFont("fontFace", height, weight)

// CreateFont $var "fontFace" height weight /ITALIC /UNDERLINE /STRIKE
$var = CreateFont("fontFace", height, weight, true, true, true)

// CreateFont $var "fontFace" height weight /UNDERLINE
$var = CreateFont("fontFace", height, weight, false, true)
```

## Delete()

Equivalent to [Delete]

```cpp
// Delete "file"
Delete("file");

// Delete /REBOOTOK "file"
Delete("file", true);
```

## DeleteRegKey()

Equivalent to [DeleteRegKey]

```cpp
// DeleteRegKey rootKey "subKey"
DeleteRegKey(rootKey, "subKey");

// DeleteRegKey /ifempty rootKey "subKey"
DeleteRegKey(rootKey, "subKey", true);
```

## Errors()

Equivalent to [IfErrors]

```cpp
// IfErrors ...
Errors()
```

## File()

Equivalent to [File]

```cpp
// File "inFile"
File("inFile");

// File "/oname=outFile" "inFile"
File("inFile", "outFile");

// File /nonfatal "/oname=outFile" "inFile"
File("inFile", "outFile", true);

// File /nonfatal /a "/oname=outFile" "inFile"
File("inFile", "outFile", true, true);

// File /nonfatal "inFile"
File("inFile", true);

// File /nonfatal /a "inFile"
File("inFile", true, true);
```

## FileRecursive()

Equivalent to [File] with `/r` flag

```cpp
// File /r "inFile"
FileRecursive("inFile");

// File /r /x "exclude" /x ... "inFile"
FileRecursive("inFile", "exclude" ...);

// File /nonfatal /r "inFile"
FileRecursive("inFile", true);

// File /nonfatal /r /x "exclude" /x ... "inFile"
FileRecursive("inFile", true, "exclude" ...);

// File /nonfatal /a /r "inFile"
FileRecursive("inFile", true, true);

// File /nonfatal /a /r /x "exclude" /x ... "inFile"
FileRecursive("inFile", true, true, "exclude" ...);
```

## GetDLLVersion()

Equivalent to [GetDLLVersion]

```cpp
// GetDLLVersion "My.dll" $var1 $var2
($var1, $var2) = GetDLLVersion("My.dll");
```

## InstType()

Equivalent to [InstType]

```cpp
// InstType /NOCUSTOM
InstType(true);

// InstType /COMPONENTSONLYONCUSTOM
InstType(false);

// InstType /CUSTOMSTRING=str
InstType(false, "str");

// InstType install_type_name
InstType("install_type_name");
```

## InstallColors()

Equivalent to [InstallColors]

```cpp
// InstallColors /windows
InstallColors(true);

// InstallColors foreground_color background_color
InstallColors("foreground_color", "background_color");
```

## LicenseBkColor()

Equivalent to [LicenseBkColor]

```cpp
// LicenseBkColor /gray
LicenseBkColor(true);

// LicenseBkColor /windows
LicenseBkColor(false);

// LicenseBkColor color
LicenseBkColor("color");
```

## MessageBox()

Equivalent to [MessageBox]

```cpp
// MessageBox MB_OK "text"
MessageBox("text");

// MessageBox MB_OK "text" /SD IDOK
MessageBox("MB_OK", "text", "IDOK");

// MessageBox MB_OK "text" /SD IDOK IDOK _lbl_0
if (MessageBox("MB_OK", "text", "IDOK"))

// MessageBox MB_OK "text" /SD IDOK IDOK 0
// MessageBox MB_OK "text" /SD IDOK IDOK _lbl_0
if (MessageBox("MB_OK", "text", "IDOK") && MessageBox("MB_OK", "text", "IDOK"))

// MessageBox MB_YESNO|MB_ICONQUESTION "text" IDNO +3
// StrCpy $var IDYES
// Goto +2
// StrCpy $var IDNO
$var = MessageBox("MB_YESNO|MB_ICONQUESTION", "text");
```

## ReserveFile()

Equivalent to [ReserveFile]

```cpp
// ReserveFile "inFile"
ReserveFile("inFile");

// ReserveFile /nonfatal "inFile"
ReserveFile("inFile", true);
```

## ReserveFileRecursive()

Equivalent to [ReserveFile] with `/r` flag

```cpp
// ReserveFile /r "inFile"
ReserveFileRecursive("inFile");

// ReserveFile /nonfatal /r "inFile"
ReserveFileRecursive("inFile", true);

// ReserveFile /r /x "exclude" /x ... "inFile"
ReserveFileRecursive("inFile", "exclude" ...);

// ReserveFile /nonfatal /r /x "exclude" /x ... "inFile"
ReserveFileRecursive("inFile", true, "exclude" ...);
```

## RMDir()

Equivalent to [RMDir]

```cpp
// RMDir "directory"
RMDir("directory");

// RMDir /REBOOTOK "directory"
RMDir("directory", true);

// RMDir /r "directory"
RMDirRecursive("directory");

// RMDir /r /REBOOTOK "directory"
RMDirRecursive("directory", true);
```

[IfAbort]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/IfAbort.md
[BrandingText]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/BrandingText.md
[CopyFiles]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/CopyFiles.md
[CreateFont]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/CreateFont.md
[Delete]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/Delete.md
[DeleteRegKey]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/DeleteRegKey.md
[IfErrors]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/IfErrors.md
[File]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/File.md
[GetDLLVersion]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/GetDLLVersion.md
[InstType]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/InstType.md
[InstallColors]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/InstallColors.md
[LicenseBkColor]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/LicenseBkColor.md
[MessageBox]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/MessageBox.md
[ReserveFile]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/.md
[RMDir]: https://github.com/NSIS-Dev/Documentation/blob/master/Reference/RMDir.md