---
layout: page-fullwidth
subheadline: software
title:  "FTS Simulator"
teaser: "The FTS Simulator is a virtual instrument rack for the First TestStation. It emulates the DMM, AWG, PSU, oscilloscope and InterconnectIO Box over virtual serial ports, so you can develop and debug OpenTAP test plans without any hardware."
meta_teaser: "A Windows simulator of the First TestStation instruments and DUTs for developing OpenTAP test plans without hardware. Open source."
breadcrumb: true
categories:
    - software
tags:
    - blog
    - content
    - post
    - post format
image:
    title: simulator.png
    thumb: simulator.png

---

---

## Purpose

FTS Simulator is an open-source Windows (WPF / .NET 8) application that simulates a First Test Station (FTS) without any physical hardware. It emulates the SCPI instruments of the station (digital multimeter, arbitrary waveform generator, power supply, oscilloscope) and the InterconnectIO Box over virtual serial ports, so an OpenTAP test plan runs against it exactly as it would against the real station.

It was developed for two reasons:

- **Learning:** it helps beginners understand how an FTS works in practice. Several tutorials, each with an electrical schematic, a simulated DUT and a ready-to-run OpenTAP test plan, cover analog, digital and communication testing.
- **Evaluation:** it lets you evaluate the FTS concept before deciding whether to build or acquire a real test station.

The simulator also works with any software that can send SCPI commands over a serial port, such as Python. The included examples are designed for the OpenTAP sequencer, using the Keysight Test Automation Editor with the free Community License.

Each simulated DUT (Device Under Test) is described by a simple XML netlist. It defines the connections between the instrument probes and the DUT pins, the relays and relay banks used to route signals, and the faults that can be injected to create different test scenarios.

## ✨ Key Features

### 1. 🔌 Simulated Instrument Rack

* **Instruments:** AWG, DMM, PSU, oscilloscope and the InterconnectIO Box, each with its own panel in the application
* **Virtual serial ports:** each instrument listens on a [com0com](https://sourceforge.net/projects/com0com/) virtual serial port, so the OpenTAP instrument drivers connect to it like to real hardware
* **Instrument models:** simulated models include the Fluke 8808A and Keysight 34401A (DMM), Keysight 33120A (AWG), Keysight E3644A (PSU) and Tektronix TBS1052B (oscilloscope)

### 2. 🧩 Defined by XML, No Code Required

* **Instrument profiles:** the SCPI command set of each instrument is defined in an XML file. Adding or changing an instrument requires no C# code change
* **Simulation setup:** a single XML file selects which instruments are active in the simulator
* **Signal map:** the InterconnectIO pins, relays and relay banks are described in an XML signal map

### 3. 🧪 DUT Simulation and Fault Injection

* **DUT profiles:** select the simulated DUT from a dropdown list, and check the DUT status for loading errors
* **Simulated components:** DUTs can include I2C, SPI and serial devices, voltage sources, and logic ICs such as the MC14599B latch. New ICs are added with an XML file
* **Faults:** inject faults (for example a broken wire) from the simulator while a test sequence runs, to check that your test plan detects them

### 4. 🎓 Tutorials

* **Eight tutorials:** from instruments wired directly to the DUT, through relay banks, open-collector outputs and digital I/O, up to a logic latch and I2C / SPI / serial communication
* **Complete material:** each tutorial includes a draw.io schematic, a DUT profile and an OpenTAP test plan
* **Create your own:** draw a schematic in draw.io with the provided FTS component library, and use an AI assistant such as Claude to generate the DUT netlist

### 5. 📊 Real-time Monitoring

* **Live execution:** watch the commands received by each instrument and the responses returned while the test sequence runs
* **DUT status:** the status box shows whether the selected DUT profile loaded correctly

### 6. 🔄 Easy Instrument Change

* **One click:** every instrument panel has a yellow button with two arrows next to its title. It opens the list of the models available for that role, with a check mark on the model in use (for example Keysight E3644A, Tektronix PWS4205 or Rigol DP821 for the power supply)
* **Several changes at once:** change as many instruments as you want, then click **Restart simulator to apply instrument changes**. FTS_Simulator restarts with the new selection and every instrument listens on its virtual serial port again
* **Saved automatically:** the selection is written to `SimulationSetup.xml`, so it is kept for the next session. The file can also be edited by hand
* **Same test plan, other instrument:** the OpenTAP test plan does not change; only the bench settings must use the matching model
* **Startup check:** at each start, the simulator checks the setup, the enabled instrument profiles and the DUT profiles, and writes the findings (`CHECK` lines) to the log

### 7. 📝 Session Log Files

* **One file per session:** every session is saved in a text file named `FTS_Simulator-<date>_<time>.txt`, in the `Logs` folder next to the executable (or in `%LOCALAPPDATA%\FTS_Simulator\Logs` when that folder is read-only)
* **Like the OpenTAP log:** one line per entry, with the time to the millisecond, the instrument, the direction (`RX` command received, `TX` response sent, `SYS` simulator message, `ERR` error) and the text. The DUT profile in use and the fault ON/OFF changes are logged too, so you can compare the file with the log of the test plan run
* **No slowdown:** the file is written by a background thread, so the serial traffic is never delayed by the disk. Very long answers, such as a waveform transfer, are shortened in the file with their full length noted
* **Readable at any time:** the file can be opened while the simulator is running. It is closed after 10 seconds without any SCPI command and reopened by the next line
* **Clear log:** the **Clear log** button empties the SCPI LOG panel, closes the current file and starts a new one, so each test run can have its own log. A button of the panel shows the current file in Explorer
* **Housekeeping:** the 20 most recent session files are kept, the older ones are deleted

### 8. 📦 Easy Installation

* **Installer:** a Windows installer (built with Inno Setup) installs the application and checks that the .NET 8 Desktop Runtime is present
* **Ready-made settings:** the OpenTAP bench settings for the simulator are included and can be imported into the Editor

## Software Location

The source code is hosted on the official GitHub repository. The installer is also available from the repository.

🔗 [FTS Simulator](https://github.com/FirstTestStation/FTS_Simulator)



{: .t60 }

{% include list-posts tag='software' %}