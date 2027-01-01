# Panel-Link USB Graphics Driver

A USB graphics driver based on **IddCx (Indirect Display Driver Class Extension)** and **UMDF**, designed for BeadaPanel USB display devices.

<img src="https://raw.githubusercontent.com/JT365/Panel-Link_USB_Graphics_Driver/main/windows.png" width="800"><br><br>
This project provides a complete implementation of a USB‑to‑virtual‑display pipeline, including device communication, mode negotiation, and frame transmission.

---

## ✨ Features

- USB video transmission using **RGB16** pixel format  
- Virtual display output via **IddCx**  
- Multi‑resolution support  
- Automatic preferred‑mode selection based on panel model 
- Panel information query (StatusLink protocol)  
- Panel brightness control  
- Fully open‑source UMDF driver implementation

---

## 🖥 Display Support

The INF matches USB vendor ID `4E58` and product ID `1001`, including interface `MI_00`. The driver requires a Status-Link-reported firmware version of at least **700**. A matching USB ID alone does not guarantee that a device or firmware has been tested.

The driver's `BeadaPanelScreenPreferedMode` table maps the model identifier (`os_version`) reported by Status-Link to a preferred mode in `s_KnownMonitorModes`. These are driver-selected width × height values, not a product specification or a complete list of supported devices. They can differ from the default resolution reported by Status-Link. Using a mode suited to the panel's physical framebuffer can avoid device-side processing such as rotation, potentially improving throughput and latency. Unlike the Linux DRM driver, this driver does not fall back to the Status-Link resolution for unmapped IDs.

| Status-Link model ID | Preferred mode (pixels) |
| --- | --- |
| 0, 1 | 800 × 480 |
| 2, 15, 16 | 480 × 1280 |
| 3, 13 | 320 × 480 |
| 4, 14 | 480 × 800 |
| 17, 18 | 480 × 480 |
| 19 | 400 × 1280 |
| 20, 255 | 480 × 854 |
| 21, 24 | 480 × 1920 |
| 22, 25 | 462 × 1920 |
| 23, 26 | 440 × 1920 |

These are the explicitly assigned IDs in [`Driver.cpp`](panel-link_usb_graphics/Driver.cpp); unassigned IDs use the default mode, 800 × 480. Actual mode availability depends on the Windows display stack and the device. See the [BeadaPanel wiki](https://elinux.org/BeadaPanel) for product information.

---

## 🔌 USB Communication

The driver selects USB interface 0 and uses bulk pipes for two protocols:

- **Status-Link** sends control requests and reads replies. The driver queries panel information, sets the panel time and sends brightness commands.
- **Panel-Link** sends display data through a bulk OUT pipe. The protocol supports many media formats, but this driver sends raw `image/x-raw, format=BGR16` frames. It converts the acquired Windows display surface to 16-bit pixel data, sends a start tag with the frame dimensions when they change, and transmits full-frame buffers asynchronously.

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
  https://nxelec.com/documents/bp/Panel-Link_USB_Media_Stream_Transport_Protocol_Rev10.pdf
  https://nxelec.com/documents/bp/Status-Link_USB_Panel_Control_Protocol_Rev13.pdf

- **Panel User Guide**  
  https://nxelec.com/documents/bp/BeadaPanel_User_Quick_Start_Guide_v1_3.pdf

> Build instructions and debugging guides will be added later.

---

## 🖥 Supported Hardware

- BeadaPanel USB display series  
- Firmware version requirement: **≥ 700**  
- USB Bulk IN/OUT communication  
- StatusLink / PanelLink protocol support  

---

## 📦 Driver Files

The driver package includes:

- `panel-link_usb_graphics.dll` — UMDF driver  
- `panel-link_usb_graphics.inf` — installation file  
- `panel-link_usb_graphics.cat` — catalog file (if signed)  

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

