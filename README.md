# Panel-Link USB Graphics Driver

A USB graphics driver based on **IddCx (Indirect Display Driver Class Extension)** and **UMDF**, designed for BeadaPanel USB display devices.

<img src="https://raw.githubusercontent.com/JT365/Panel-Link_USB_Graphics_Driver/main/windows.png" width="800"><br><br>
This project provides a complete implementation of a USB‑to‑virtual‑display pipeline, including device communication, mode negotiation, and frame transmission.

---

## ✨ Features

- USB video transmission using the Panel-Link format string `"image/x-raw, format=BGR16"`
- Virtual display output via **IddCx**  
- Multi‑resolution support  
- Automatic preferred‑mode selection based on panel model 
- Panel information query (StatusLink protocol)  
- Reads the `LCDBrightness` registry setting (INF default: **100**) and sends
  it to the panel at driver start; Windows display settings do not currently
  provide a brightness slider
- Fully open‑source UMDF driver implementation

---

## 🖥 Display Support

The INF matches USB vendor ID `4E58` and product ID `1001`, including interface `MI_00`. The driver requires a Status-Link-reported firmware version of at least **700**. A matching USB ID alone does not guarantee that a device or firmware has been tested.

The driver's `BeadaPanelScreenPreferedMode` table maps the model identifier (`os_version`) reported by Status-Link to a preferred Windows display mode. The table below combines those modes with the model names, panel resolutions and active-area dimensions listed by the Linux DRM driver's `santa_claus` table. Linux panel resolution and Windows preferred mode can differ in orientation: the Windows mode is selected to suit the panel's physical framebuffer and may avoid device-side processing such as rotation, potentially improving throughput and latency. These are driver parameters, not a complete product catalogue or independent product specifications. Unmapped model IDs use the driver's default 800 × 480 mode.

| Model | Status-Link model ID | Linux DRM driver mode (pixels) | Windows preferred mode (pixels) | Active area (mm) |
| --- | --- | --- | --- | --- |
| 2 | 17 | 480 × 480 | 480 × 480 | 53 × 53 |
| 2W | 18 | 480 × 480 | 480 × 480 | 70 × 70 |
| 3 | 3 | 320 × 480 | 320 × 480 | 40 × 62 |
| 3C | 13 | 480 × 320 | 320 × 480 | 62 × 40 |
| 4 | 4 | 480 × 800 | 480 × 800 | 56 × 94 |
| 4C | 14 | 800 × 480 | 480 × 800 | 94 × 56 |
| 5, 5C, 5T | 0, 10, 11 | 800 × 480 | 800 × 480 | 108 × 65 |
| 7 | 1 | Not listed | 800 × 480 | Not listed |
| 5S | 20 | 480 × 854 | 480 × 854 | 62 × 110 |
| 6 | 2 | 480 × 1280 | 480 × 1280 | 60 × 161 |
| 6C, 6S | 15, 16 | 1280 × 480 | 480 × 1280 | 161 × 60 |
| 7C | 12 | 800 × 480 | 800 × 480 | 62 × 110 |
| 7S | 19 | 1280 × 400 | 400 × 1280 | 190 × 59 |
| 8, Y | 21, 24 | 480 × 1920 | 480 × 1920 | 54 × 219 |
| 9, Z | 23, 26 | 462 × 1920 | 462 × 1920 | 55 × 226 |
| 11, X | 22, 25 | 440 × 1920 | 440 × 1920 | 58 × 253 |
| Unidentified | 255 | Not listed | 480 × 854 | Not listed |

The Windows preferred modes come from [`Driver.cpp`](panel-link_usb_graphics/Driver.cpp); the DRM modes and physical parameters come from the [Linux driver's `santa_claus` table](https://github.com/JT365/beada/blob/mint-7.0.0/src/beada_device.c). Model names and dimensions are also listed in the [BeadaPanel wiki](https://elinux.org/BeadaPanel). Actual mode availability depends on the Windows display stack and the connected device.

---

## 🔌 USB Communication

The driver selects USB interface 0 and uses bulk pipes for two protocols:

- **Status-Link** sends control requests and reads replies. The driver queries panel information, sets the panel time and sends brightness commands.
- **Panel-Link** sends display data through a bulk OUT pipe. The protocol supports many media formats, but this driver uses the format string `"image/x-raw, format=BGR16, height=<height>, width=<width>, framerate=0/1"`. This string describes the stream to the panel; `BGR16` is the format-string value, not a claim about the original Windows surface's pixel format. The driver converts the acquired display surface to 16-bit pixel data, sends a start tag when frame dimensions change, and transmits full-frame buffers asynchronously.

The implementation identifies the configured pipes by index: 1 for Panel-Link OUT, 2 for Status-Link IN and 3 for Status-Link OUT. These are pipe indices, not necessarily USB endpoint numbers. The protocol specifications are linked in the Documentation section below; the packet implementations are in [`PanelLinkProtocol.c`](panel-link_usb_graphics/PanelLinkProtocol.c) and [`StatusLinkProtocol.c`](panel-link_usb_graphics/StatusLinkProtocol.c).

---

## 📌 Project Status

This repository contains:

- Full driver source code  
- INF installation file  
- UMDF driver DLL  
- Prebuilt binaries under `x64/Release/`  
- GPL V3 license  

Developers can rebuild the driver using Visual Studio 2022 + WDK.

---

## 📄 Documentation

To keep documentation clean and easy to update, detailed technical documents are hosted externally:

- **USB Protocol Specification**  
  - [Panel-Link USB Media Stream Transport Protocol, Rev. 1.0](https://nxelec.com/documents/bp/Panel-Link_USB_Media_Stream_Transport_Protocol_Rev10.pdf)
  - [Status-Link USB Panel Control Protocol, Rev. 1.3](https://nxelec.com/documents/bp/Status-Link_USB_Panel_Control_Protocol_Rev13.pdf)

- **Panel User Guide**  
  https://nxelec.com/documents/bp/BeadaPanel_User_Quick_Start_Guide_v1_3.pdf

> Build instructions and debugging guides will be added later.

---

## 📦 Driver Files

The driver package includes:

- `panel-link_usb_graphics.dll` — UMDF driver  
- `panel-link_usb_graphics.inf` — installation file  
- `panel-link_usb_graphics.cat` — catalog file

---

## 🔧 Build (Short Version)

> Full build guide will be added later.

- Visual Studio 2022  
- Windows Driver Kit (WDK)  
- Open the solution and build `x64 / Release`  
- Output binaries will appear in the Release folder  

---

## 📜 License

This project is licensed under the **GPL V3 License**.  
See the `LICENSE` file for details.

---

## 🤝 Contributing

Issues and pull requests are welcome.  
A detailed contributing guide will be added in the future.

