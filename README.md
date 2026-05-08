# PolarFire SoC Flight Controller

**ECE 520/L: System-on-Chip Design | Spring 2026 Final Project**
**Author:** Cristian Robles
**Instructor:** Professor Aaron Nanas


---

## Project Overview

This project replaces a Raspberry Pi flight controller with a PolarFire SoC, building the hardware and software infrastructure needed to drive a tethered drone platform from a custom FPGA peripheral through embedded Linux. The work establishes the foundation for follow-on flight-software development using NASA JPL's F´ framework.

Using an SoC instead of a microcontroller provides deterministic hardware I/O in fabric, a clean separation between safety-critical hardware logic and high-level software, and a single device that combines RISC-V application cores with reconfigurable FPGA logic.

## System Architecture

The design partitions work between the FPGA fabric and the Linux side of the SoC:

- **FPGA fabric:** custom IP that handles raw hardware inputs and exposes them through a memory-mapped register file.
- **Bus fabric:** standard AMBA bridge connecting the custom IP into the MSS address space.
- **MSS / Linux:** RISC-V application cores running embedded Linux, providing networking, scripting, and high-level control.
- **External link:** UDP over Ethernet to an ESP32 that drives the drone.

## Hardware Design (PL)

A custom HDL IP was developed in Verilog to read hardware switches, synchronize and debounce them, and present the result through a simple register file accessible from the processor side. The IP is integrated into Microchip's PolarFire SoC reference design in Libero and mapped into the MSS address space.

## Software Design (PS)

Embedded Linux runs on the application cores, booting from SD with a Microchip-supplied Yocto image. Rather than writing a kernel-mode driver, the custom IP is exposed to userspace through the standard UIO mechanism, with a device-tree overlay loaded at runtime to declare the peripheral. Userspace Python applications then access the registers directly via `mmap()`.


## Interfaces and Peripherals Used

- DIP switches on the development board (input to the custom IP)
- Gigabit Ethernet (Linux networking, UDP to the drone)
- SD card (boot media)
- UART (serial console)
- FPGA fabric (hosts the custom IP)
- External ESP32 over Wi-Fi (drives the drone motors based on UDP commands)

## Verification and Testing

Verification was done at multiple layers:

- **HDL simulation** of the custom IP and its sub-blocks, including the bus protocol and debouncer behavior.
- **End-to-end functional testing** by toggling hardware switches and observing the resulting drone motor behavior.


## Project Demonstration
 
![Drone Control Demo](Images/DroneControl.gif)
 
The demo shows Linux booting on the SoC, the custom peripheral being read from userspace, and hardware switch toggles producing the expected drone motor responses over the network.

## How to Run the Project

1. Open the Libero project, generate the bitstream, and program the PolarFire SoC Discovery Kit.
2. Boot the board from the supplied SD card image and connect over Ethernet.
3. Load the device-tree overlay to expose the custom IP to userspace.
4. Run the included Python applications to read switches and drive the drone via the ESP32.


## Conclusion

This project delivered a working SoC-based flight controller that integrates a custom HDL peripheral with embedded Linux on a single device, proven end-to-end by driving a real drone from hardware switch inputs.

The main challenge was mapping the course's Vivado/Vitis-on-Zynq workflow onto the equivalent Libero/Yocto-on-PolarFire flow without losing any of the required deliverables. Working through bus integration, device-tree overlays, and userspace access turned out to be the most valuable part of the project, and the resulting infrastructure is now ready to support the follow-on F´ flight-software work.
