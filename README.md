<h1 align="center">Microchip Mplab X - PIC and AVR Firmware IDE on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1668b0?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Microchip Mplab X - PIC firmware IDE, AVR debugging, XC8 compiler, MPLAB ICD toolchain</i></p>

<p align="center"><img src="./assets/cover.png" alt="Microchip Mplab X on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://cache-web.github.io/microchip-mplab-x/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Microchip Mplab X

MPLAB X is Microchip's cross-platform integrated development environment for writing, building, and debugging firmware on PIC and AVR microcontrollers. It bundles the XC compiler toolchains, MPLAB Code Configurator, and debugger support for hardware programmers into a single NetBeans-based IDE.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Required for plugin and compiler downloads | Broadband connection |
| Storage | 4 GB free space | 10 GB free on SSD |
| Debugger | MPLAB Snap or PICkit 4 | MPLAB ICD 4 or Real ICE |

## Recipes

### Recipe 1: Create a blinky project for a PIC16F

Start a new standalone project targeting a specific PIC part.

1. Choose **File > New Project**, then **Microchip Embedded > Standalone Project**.
2. Select the device family and exact part number, click **Next**.
3. Pick a hardware tool such as **Snap** or **Simulator**, then the XC8 compiler.
4. Name the project and finish, then replace the generated `main.c` with your LED toggle loop.

**Gotcha:** The selected compiler version must match the installed XC8 release, otherwise the build fails with a missing toolchain path.
​
### Recipe 2: Import an existing MPLAB X project folder

Open a project someone shared without reconfiguring it from scratch.

1. Choose **File > Open Project**.
2. Browse to the folder containing the `.X` project directory, not the `.c` file.
3. Select the project and click **Open Project**.
4. If the compiler is missing, click the warning banner and install the requested version.

**Gotcha:** Opening the parent source folder instead of the `.X` directory shows no project and leaves the editor empty.

### Recipe 3: Configure a hardware debug session with ICD 4

Set up breakpoints and single-step on real silicon.
​
1. Connect the ICD 4 to the target board and the PC.
2. Right-click the project, choose **Properties > Conf: [default] > ICD 4**.
3. Confirm the device and voltage options, then click **OK**.
4. Click the **Debug Project** toolbar button to flash and halt at `main`.

**Gotcha:** The target must be externally powered; ICD 4 supplies limited current and browns out on boards with motors or bright LEDs.

### Recipe 4: Generate peripheral setup with MPLAB Code Configurator

Produce initialization code for pins, ADC, or UART without hand-writing registers.

1. Open **Tools > Embedded > MPLAB Code Configurator**.
2. Choose the device, then add a peripheral module such as **UART1**.
3. Set baud rate and pin mapping in the module panel, then click **Generate Code**.
4. Call the generated `SYSTEM_Initialize()` and your module init from `main.c`.

**Gotcha:** Regenerating code overwrites anything you edited inside the generated files; keep custom logic in separate source files.

### Recipe 5: Switch a project between simulator and hardware

Test logic on the PC before committing hardware time.
​
1. Open **Project Properties > Conf: [default]**.
2. Select **Simulator** in the hardware tool list.
3. Set breakpoints and run with **Debug Project** to step through code without a board.
4. Switch back to the programmer entry when ready to flash.
​
**Gotcha:** Simulator peripherals are simulated, so timing-sensitive and analog behavior may not match the real device.

### Recipe 6: Read device memory in the debugger

Inspect program flash or EEPROM contents while halted.

1. Start a debug session and pause at a breakpoint.
2. Open **Window > Debugging > Memory**.
3. Enter the address or select a memory region from the dropdown.
4. Right-click the pane to export the buffer to a file if needed.

**Gotcha:** The Memory window only refreshes while halted; values appear stale during a live run.

## FAQ

### How do I switch a project's compiler version in MPLAB X?

Open **Project Properties > Conf: [default]**, select the compiler entry in the tool list, and use the version dropdown. The required version is also shown in the project dashboard when a build fails.

### Why does MPLAB X report a missing toolchain on first build?

The XC compiler is a separate download from the IDE. Install the matching XC8, XC16, or XC32 package and restart the IDE so it registers the toolchain path.

### Can I program a PICkit 4 from MPLAB X without a debug session?

Yes. Use **Run > Make and Program Device** to flash and run without halting. Debug mode uses a different download path and halts at `main`.

### Where does MPLAB X store project build output?

Object files and the HEX image land in the project's `dist/<configuration>/` folder, with intermediate objects under `build/<configuration>/`.

## Notes

MPLAB, PIC, AVR, XC8, and associated tool names are trademarks or registered trademarks of Microchip Technology Incorporated. This page describes the Windows build of MPLAB X IDE and is not affiliated with or endorsed by Microchip.

<!-- m:0434fb192a -->

