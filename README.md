<div align="center">

# Hi, I'm Emily Chan 👋

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=EC4899&center=true&vCenter=true&random=false&width=600&lines=Computer+Engineering+%40+McMaster;Embedded+Systems+%26+Hardware+Design)](https://git.io/typing-svg)

</div>

---

## About Me

I'm a Computer Engineering student at McMaster University who enjoys building at the intersection of hardware and software. I'm particularly interested in embedded systems, robotics, and hardware design, and love taking projects through the entire stack, from schematics and PCB design to embedded firmware and software.

---

## Projects

<table>
<tr>
<td width="42%">
<img src="https://github.com/emilylinchan/hermit-crab/blob/main/hardware/cad/Hermit_Prototype.png" alt="Hermit Crab quadruped robot" width="100%">
</td>
<td width="58%">
<h3>🦀 Hermit Crab — Quadruped Robot <sub><em>(in progress)</em></sub></h3>
<p>Custom 4-layer PCB integrating an ESP32-S3, IMU, OLED, and buck/LDO power architecture, with dual-core FreeRTOS firmware for real-time motion control, servo interpolation, and Wi-Fi/CLI interfaces.</p>
<p><em>Altium · C++ · ESP32 · FreeRTOS</em></p>
<p><a href="https://github.com/emilylinchan/hermit-crab">Repo →</a> · <a href="https://youtu.be/UnXPqfklwHU">Demo →</a></p>
</td>
</tr>

<tr>
<td width="42%">
<img src="https://github.com/emilylinchan/logic-analyzer/blob/main/docs/i2c_annotated_thumbnail.png" alt="Python waveform viewer showing captured signals" width="100%">
</td>
<td width="58%">
<h3>📡 FPGA Logic Analyzer</h3>
<p>8-channel Verilog logic analyzer on the Intel MAX 10 with configurable sampling, trigger logic, and on-chip memory buffering. Captures stream to a host over my own reusable <a href="https://github.com/emilylinchan/uart-verilog">UART IP core</a>, where a Python tool renders the waveforms.</p>
<p><em>Verilog · Quartus Prime · QuestaSim · Python</em></p>
<p><a href="https://github.com/emilylinchan/logic-analyzer">Repo →</a> · <a href="https://youtu.be/mqicU0098UM">Demo →</a></p>
</td>
</tr>

<tr>
<td width="42%">
<img src="https://github.com/emilylinchan/led-spectrum/blob/main/assets/led_spectrum.png" alt="512-LED panel displaying a live audio spectrum" width="100%">
</td>
<td width="58%">
<h3>🎵 LED Audio Spectrum Visualizer</h3>
<p>A terminal-based C++ spectrum visualizer extended into a physical 512-LED display — custom hardware plus an ESP32 handling UDP communication and WS2812B control, driving real-time FFT visualization across two chained panels.</p>
<p><em>C++ · ESP32 · WS2812B · UDP</em></p>
<p><a href="https://github.com/emilylinchan/led-spectrum">Repo →</a> · <a href="https://youtu.be/wcKMABsJvr0">Demo →</a></p>
</td>
</tr>

<tr>
<td width="42%">
<img src="https://github.com/emilylinchan/tof-spatial-mapping/blob/main/docs/images/results.png" alt="3D point cloud generated from ToF scan data" width="100%">
</td>
<td width="58%">
<h3>🗺️ Spatial Mapping System</h3>
<p>Embedded 360° time-of-flight mapping system on an MSP432, written in C and ARM Assembly for sensor acquisition, motor control, and autonomous navigation. A Python pipeline turns UART telemetry into 3D point-cloud visualizations.</p>
<p><em>C · MSP432 · ARM Assembly · Python</em></p>
<p><a href="https://github.com/emilylinchan/tof-spatial-mapping">Repo →</a></p>
</td>
</tr>
</table>

**Other Projects**

- [UART IP Core](https://github.com/emilylinchan/uart-verilog) ([demo](https://youtu.be/gm2INJvLMKM)) — parameterized Verilog UART with TX/RX modules, baud generator, and self-checking testbench
- [INA228 Driver](https://github.com/emilylinchan/ina228-driver) ([demo](https://youtu.be/eXcZ65j4AdI)) — platform-independent I²C power-monitor driver and a Python-based real-time telemetry visualization tool

---

## Experience

### 🖥️ Graphics Hardware Validation Intern — **Intel** <sub>(Incoming, May 2027)</sub>

### 🤖 McMaster Exoskeleton <sub>(Sept 2025 – Present)</sub>
**Sensing & Actuation Lead** <sub>(June 2026 – Present)</sub>
- Leading a 10-student technical team in the electrical development of joint control PCBs for a lower-limb exoskeleton and developing embedded firmware for sensor integration and actuator control

**Power Architecture Member** <sub>(Sept 2025 – May 2026)</sub>
- Designed a low-voltage power distribution PCB in Altium and wrote STM32 firmware in C for power monitoring, precharge control, fault detection, and CAN/I2C/UART communication
- Built Python tools for real-time power and CAN telemetry logging and visualization

### 🛠️ Automation Intern — **Indusflow Systems** <sub>(May 2026 – Aug 2026)</sub>
- Engineered automation solutions by developing scripts and integrating APIs to streamline cross-platform workflows
- Built RPA workflows to improve operational efficiency and reduce manual effort
---

## Beyond Engineering

Competitive boxer and kickboxer representing Canada internationally in Italy, Hungary, South Africa, and Turkey.

- 🏆 **4× Canadian National Kickboxing Champion**
- 🥇 **WAKO North American Open Champion** <sub>(Sept 2025)</sub>
- 🥇 **WMO Canadian Pro/Am Featherweight Champion** <sub>(Jul 2025)</sub>
- 🥉 **WAKO Junior World Championships Bronze Medalist** <sub>(Aug 2024)</sub>
- 🥇 **WAKO Turkish World Cup Gold Medalist** <sub>(May 2024)</sub>

---

## Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-2E86C1?style=for-the-badge&logoColor=white)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-1A5276?style=for-the-badge&logoColor=white)
![ARM Assembly](https://img.shields.io/badge/ARM%20Assembly-C1272D?style=for-the-badge&logoColor=white)

**Embedded & Hardware**

![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![MSP432](https://img.shields.io/badge/MSP432-CC0000?style=for-the-badge&logo=texasinstruments&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-6DB33F?style=for-the-badge&logoColor=white)
![Intel FPGA](https://img.shields.io/badge/Intel%20FPGA-0071C5?style=for-the-badge&logo=intel&logoColor=white)

**EDA & Simulation**

![Altium Designer](https://img.shields.io/badge/Altium%20Designer-A5915F?style=for-the-badge&logo=altiumdesigner&logoColor=white)
![Quartus Prime](https://img.shields.io/badge/Quartus%20Prime-0071C5?style=for-the-badge&logoColor=white)
![QuestaSim](https://img.shields.io/badge/QuestaSim-00A9CE?style=for-the-badge&logoColor=white)
![LTspice](https://img.shields.io/badge/LTspice-A2AD00?style=for-the-badge&logo=ltspice&logoColor=white)

**Also work with** — Git · Linux · CMake · SQL · pandas · MATLAB · PowerShell · Bash · Azure · Power BI · Power Automate · n8n · AutoDesk Inventor

---

<div align="center">

*Let's connect!* &nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/emilylinchan)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](https://mail.google.com/mail/?view=cm&fs=1&to=emilylinchan@gmail.com)

</div>
