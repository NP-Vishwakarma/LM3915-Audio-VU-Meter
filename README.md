
<h1 align="center">LM3915-Based Audio VU Meter
</h1>

<p align="center">  
  <b>A DIY analog audio level indicator designed and integrated into an Ahuja SSB-45EM amplifier.</b>

</p>

<p align="center">
<img src="Images/top%203d.png" width="75%" alt="LM3915 Audio VU Meter PCB 3D View">
</p>

<p align="center">
<b>Analog Electronics | Audio Engineering | PCB Design</b>
</p>

## Overview

This project adds a custom **LM3915-based analog VU (Volume Unit) meter** to an **Ahuja SSB-45EM** PA amplifier, which lacks built-in visual audio level indication. Designed around a dedicated custom PCB, it provides real-time LED monitoring of the audio signal directly inside the amplifier without requiring any microcontroller or firmware.

---

## Key Features

- **Logarithmic Response:** Built around the LM3915 dot/bar display driver (3 dB per step) tailored for audio signals.
- **10-LED Display:** Real-time, 10-level visual representation of audio intensity.
- **Purely Analog:** No microcontroller, code, or firmware required.
- **Custom PCB:** Dedicated board layout with 3D renders and Gerber files ready for fabrication.
- **PA Amp Integration:** Specifically sized and designed to fit the Ahuja SSB-45EM amplifier.

---

## Hardware & Components

| Component | Purpose |
| :--- | :--- |
| **LM3915 IC** | Logarithmic LED display driver |
| **LEDs (×10)** | Audio signal level indication |
| **Resistors** | Signal conditioning and LED current setting |
| **Capacitors** | Input coupling, filtering, and supply stabilization |
| **Custom PCB** | Compact circuit implementation |
| **Ahuja SSB-45EM** | Target PA amplifier for integration |

---

## Working Principle

The **LM3915** drives a chain of 10 LEDs in response to an incoming analog audio voltage. Unlike linear drivers, it uses a **logarithmic scale**, which closely matches human hearing perception. As the amplitude of the audio signal rises, the IC illuminates progressively higher LEDs—giving an immediate, intuitive visual readout of the amplifier's output level.

## Audio Signal Flow

```mermaid
flowchart LR
    A[Ahuja SSB-45EM<br/>Audio Signal] --> B[Input Conditioning<br/>& Sensitivity]
    B --> C[LM3915 Logarithmic<br/>Display Driver]
    C --> D[10-LED Bar / Dot<br/>Level Indicator]
```

## PCB Design

The circuit was developed into a dedicated PCB layout, with corresponding 3D visualizations and manufacturing files.

## 3D PCB Views



<p align="center">
<img src="Images/side1%203d.png" width="75%" alt="PCB 3D Side View 1">
<br>
<em>PCB perspective view - Side 1</em>
</p>

<p align="center">
<img src="Images/side2%203d.png" width="75%" alt="PCB 3D Side View 2">
<br>
<em>PCB perspective view - Side 2</em>
</p>


## PCB Design


<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="Images/front.png" width="100%" alt="PCB Top View">
      <br>
      <strong><em>Front Copper / Silkscreen</em>
    </td>
    <td align="center" width="50%">
      <img src="Images/bottom.png" width="100%" alt="PCB Bottom View">
      <br>
      <strong><em>Bottom Copper Layer</em>
    </td>
  </tr>
</table>


---


## Amplifier Integration

The VU meter was designed as an additional feature for an existing Ahuja SSB-45EM amplifier.

The original amplifier did not include a visual audio level indicator. This DIY modification introduced an LED-based monitoring system to enhance the functionality and visual feedback of the amplifier.

The circuit provides a visual indication of changing audio signal levels through a 10-LED display.


### 3D Video Preview

- [Download / View 3D PCB Video (MP4)](Images/your-video-name.mp4)


## 📁 Project Structure

```text
VU-Meter/
├── Documentation/          # PCB design documentation
│   └── VU-Meter-PCB-Design.pdf
│
├── Images                 # PCB layouts and 3D renders
│
├── Manufacturing/          # PCB fabrication files
│   └── Gerber-Files.zip
│
└── README.md
```
---

## Manufacturing Files

The PCB fabrication files are located in the [`Manufacturing/`](Manufacturing/) directory. The Gerber archive can be uploaded directly to fabrication services such as **JLCPCB**, **PCBWay**, or **LionCircuits**.

- [Gerber Files (ZIP)](Manufacturing/Gerber-Files.zip)

## Documentation

The complete PCB design documentation and circuit schematic are located in the [`Documentation/`](Documentation/) directory.

- [PCB Design Documentation (PDF)](Documentation/)

---

## Applications

- DIY audio amplifiers & PA systems
- Analog audio level monitoring
- Custom audio equipment mods
- Analog electronics prototyping & education

---
## Roadmap

- [ ] Complete PCB fabrication and assembly guide
- [ ] Improved signal conditioning and calibration notes
- [ ] Custom front-panel enclosure integration
- [ ] LED display layout and brightness optimization

---

<p align="center">
  Designed and built by <a href="https://github.com/NP-Vishwakarma">NP-Vishwakarma</a>
</p>
