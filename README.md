<h1 align="center">Iar Embedded Workbench - Firmware Compiler and Debugger for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ffa500?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Iar Embedded Workbench - embedded C compiler, microcontroller debugger, firmware build toolchain, IDE for MCUs</i></p>

<p align="center"><img src="./assets/cover.png" alt="Iar Embedded Workbench on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup on Windows 10/11</h2>
​
<p align="center">
  <a href="https://abigailpetrov2003.github.io/iar-embedded-workbench/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Iar Embedded Workbench

Iar Embedded Workbench is a compiler and debugger toolchain from IAR Systems for building and testing firmware on microcontrollers. It combines an IDE, C/C++ compiler, linker, and debugger in one environment so embedded developers can edit, build, flash, and step through MCU code without leaving the toolchain.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 16 GB |
| GPU or network | 1280x800 display | 1920x1080 display, USB port for probe |
| Storage | 8 GB free | 20 GB free SSD |
| Product-specific | Supported debug probe (J-Link, I-jet, ST-Link) | Latest probe firmware and device support package |

## Recipes

### Recipe 1: Create a new C project for a target MCU

Start a fresh firmware project bound to a specific microcontroller.

1. Open `Project > Create New Project`.
2. Choose the `C` project template and click `OK`.
3. In `Project > Options > General Options`, pick your device from the `Target` tab list.
4. Save the project inside a folder with no spaces in its path.

**Gotcha:** If your exact part number is missing from the target list, install the matching device support package before creating the project.

### Recipe 2: Build the workspace and read the linker map
​
Compile and link the project, then inspect where code and data landed.

1. Press `F7` or use `Project > Rebuild All`.
2. Open the `Build` window at the bottom to check for warnings.
3. Go to `Project > Options > Linker > List` and enable the `.map` file output.
4. Rebuild and open the generated `.map` file to review section placement.

**Gotcha:** An incremental build can hide stale object files; use `Rebuild All` when a map or size result looks wrong.

### Recipe 3: Set a hardware breakpoint and step through firmware

Halt execution on a specific line and walk the code on real hardware.

1. Connect your probe and select it under `Project > Options > Debugger > Setup`.
2. Start a session with `Project > Download and Debug`.
3. Click the gutter beside a source line to place a breakpoint.
4. Use `Step Over` and `Step Into` on the debug toolbar to advance execution.
5. Inspect variables in the `Watch` window.

**Gotcha:** Code running from flash may hit a limited number of hardware breakpoints, so software breakpoints can fail in read-only memory.

### Recipe 4: Add a source file and header to an existing project
​
Bring new driver code into the build without breaking include paths.

1. Right-click the project group in the `Workspace` window and choose `Add > Add Files`.
2. Select the new `.c` and `.h` files.
3. Open `Project > Options > C/C++ Compiler > Preprocessor` and add the header folder to `Additional include directories`.
4. Rebuild with `F7` and resolve any include errors.

**Gotcha:** Adding a file to the workspace does not add its folder to the include path; set that path explicitly or the compiler will not find the header.

### Recipe 5: Switch the optimization level for release

Change compiler optimization before producing a release image.

1. Open `Project > Options > C/C++ Compiler > Optimizations`.
2. Select the desired optimization level from the dropdown.
3. Check the size and speed tradeoff by rebuilding and reading the `.map` file.
4. Save the settings and run a full `Rebuild All`.

**Gotcha:** Higher optimization can reorder or eliminate code, which may break variables you expected to watch in the debugger; mark them `volatile` where needed.

### Recipe 6: Save and reload a debug session configuration
​
Reuse probe, target, and startup settings across debug runs.

1. Configure the debugger in `Project > Options > Debugger`.
2. Set the download and reset behavior under the `Download` tab.
3. Use `Project > Save` so settings persist in the project file.
4. Relaunch with `Project > Download and Debug` to confirm the session reloads.

**Gotcha:** Debugger settings stored per project do not carry over to a new project, so recheck the probe selection after copying source files.

## FAQ

### How do I point Iar Embedded Workbench at a different debug probe?
Open `Project > Options > Debugger > Setup` and change the driver dropdown to match your probe, then reconnect the session.

### Where does Iar Embedded Workbench store device support files?
Device and target definitions live in the installation's config directory; updating them is done through the device support package installer, not the IDE menus.

### Can I build from the command line without the IDE?
Yes. The compiler and linker ship with command-line executables (`icc`, `ilink`) that can be scripted for CI builds outside the GUI.

### Why does my build stop with an undefined symbol error?
Usually a source file is excluded from the build or a library is missing from `Project > Options > Linker > Library`; check the file list and library entries.

## Notes

Iar Embedded Workbench is a product of IAR Systems. Windows, J-Link, I-jet, and ST-Link are trademarks of their respective owners. Feature availability and device support depend on your license and installed packages.

<!-- m:d66fe99009 -->
