## Concatenating constants with strings

Unlike variables, constants cannot be concatenated with strings

**Example #1:**

```cpp
File(${NSISDIR} . "\\Includes\\LogicLib.nsh");
// => File "$${NSISDIR}\Includes\LogicLib.nsh"
```

**Example #2:**

```cpp
#define NSISDIR "${NSISDIR}"

File(NSISDIR . "\\Includes\\LogicLib.nsh");
// => File "$${NSISDIR}\Includes\LogicLib.nsh"
```

Unfortunately, constants can't be mixed with strings either

**Example #3:**

```cpp
File("${NSISDIR}\\Includes\\LogicLib.nsh");
// => File "$${NSISDIR}\Includes\LogicLib.nsh"
```