# 4-Layer PCB Design & SI/PI Analysis (STM32 UART Interface)

> **Course:** Electromagnetic Compatibility and High-Speed PCB Design (4th Year, BSc)  
> **Timeline:** Fall 2026  
> **Tools:** Altium Designer, ANSYS SIwave  

Design of a 4-layer printed circuit board featuring an **STM32F042** microcontroller, an **ADM3202** RS-232/UART transceiver, and a **MIC4680** switching voltage regulator (24 V to 3.3 V), followed by comprehensive Signal Integrity (SI) and Power Integrity (PI) simulations in ANSYS SIwave.

## Hardware & Stackup Highlights
* **4-Layer Stackup:** Dedicated internal ground (GND) and power planes for controlled impedance and low-inductance return paths.
* **Impedance Matching:** UART TX/RX traces routed for 50 Ω characteristic impedance with proper via stitching.
* **Power Delivery:** 24 V input stepped down to 3.3 V via MIC4680 buck regulator with localized decoupling network.
* **Design Scope Note:** As this was an academic project focused specifically on UART signal integrity and PDN simulation, the schematic was intentionally kept minimal—omitting auxiliary circuits such as programming/debug headers (SWD/JTAG) and an external crystal oscillator.
### Schematic & PCB Layout
![Schematic](Hardware/schematic.png)
![PCB Layout](Hardware/pcb.png)

## Signal & Power Integrity (ANSYS SIwave)
Key simulation results evaluating the Power Delivery Network (PDN) and high-speed signal behavior:

* **DC IR Drop & Current Density:** Verified voltage drop and current distribution across power planes and traces.
* **PDN Impedance (Z-Parameters):** Compared PDN impedance with and without decoupling capacitors against target impedance.
* **TDR & Eye Diagram:** Analyzed transmission line reflections, impedance discontinuities, and UART signal quality.

### Simulation Results

#### DC IR Drop & Current Density
![GND Plane Voltage](simulations/dc_voltage_gnd_plane.png)
![3.3V Power Plane Voltage](simulations/dc_voltage_pwr_plane.png)
![GND Plane Current Density](simulations/dc_current_density_gnd.png)

#### PDN Impedance (Without vs. With Decoupling)
![PDN Impedance Without Decoupling](simulations/pdn_impedance_without_decoupling%20cond.png)
![PDN Impedance With Decoupling](simulations/pdn_impedance_with_decoupling%20cond.png)

#### TDR & Eye Diagram
![TDR UART Pin 17](simulations/tdr_uart_pin17.png)
![TDR UART Pin 18](simulations/tdr_uart_pin18.png)
![Eye Diagram](simulations/eye_diagram.png)
