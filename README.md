# Custom Divider IP Integration for HPS/FPGA SoC Platform

This project demonstrates the complete design, integration, and software interfacing of a custom hardware accelerator within a Cyclone V HPS/FPGA System-on-Chip environment using Intel Quartus Prime, Platform Designer (Qsys), and embedded C programming. The implementation was developed as part of the COE838 System-on-Chip laboratory sequence and focuses on hardware/software co-design through Avalon Memory-Mapped communication between the Hard Processor System (HPS) and FPGA fabric.

The project replaces the default multiplier-based accelerator with a custom LPM Divider IP core, creating a hardware division unit capable of performing quotient and remainder calculations directly in FPGA logic. The system highlights how computational tasks can be offloaded from software into dedicated hardware modules while maintaining processor-level control through memory-mapped registers.

## Project Overview

The design integrates a custom divider hardware module into a full SoC architecture composed of:

* Cyclone V FPGA fabric
* ARM-based Hard Processor System (HPS)
* Avalon Memory-Mapped interfaces
* Custom Divider IP core
* Embedded Linux C application running on the HPS

The hardware system was constructed in Platform Designer by connecting the HPS subsystem with custom Avalon-MM slave interfaces responsible for divider control and data communication. The divider IP was instantiated in the top-level VHDL design and connected using dedicated control, reset, start, quotient, remainder, numerator, and denominator signals. The software application running on the HPS communicates with the FPGA accelerator by directly reading and writing to mapped register addresses through `/dev/mem`.

## Hardware Design

The custom divider accelerator was implemented using the Intel LPM Divider IP core and integrated into the FPGA subsystem through Avalon-MM interfaces. Two separate memory-mapped regions were used:

### Divider Control Interface

Used for:

* Start signal assertion
* Reset signal control
* Done signal monitoring

### Divider Data Interface

Used for:

* Numerator input
* Denominator input
* Quotient output
* Remainder output

The divider module operates using hardware handshaking signals:

* 'start' - initializes a division operation
* 'reset' - clears internal states
* 'done' - indicates completion of computation

The design demonstrates how hardware accelerators can behave as peripherals within the processor address space while maintaining synchronization between FPGA logic and software execution.

## Software Implementation

The embedded C application running on the HPS performs the following sequence:

1. Opens '/dev/mem' to access FPGA physical memory
2. Maps lightweight HPS-to-FPGA bridge addresses into virtual memory
3. Writes numerator and denominator operands into FPGA registers
4. Asserts the hardware start signal
5. Polls the done register until computation completes
6. Reads quotient and remainder outputs from the FPGA
7. Verifies hardware outputs against software-computed results

Communication with the hardware accelerator is handled using:

alt_write_word()
alt_read_word()

These functions perform low-level memory-mapped I/O transactions between the processor and FPGA registers. The implementation also demonstrates synchronization techniques commonly used in embedded hardware systems, including register polling, control signal pulsing, and hardware reset sequencing.

## Verification and Testing

Extensive functional verification was performed using a combination of standard arithmetic tests and edge-condition scenarios. The divider was validated against:

* Divide-by-zero conditions
* Zero numerator operations
* Equal operand divisions
* Numerator smaller than denominator
* Large operand boundary values
* Quotient and remainder consistency checks

Software-generated expected outputs were compared directly against FPGA-generated results to verify arithmetic correctness and proper hardware operation. Additional defensive checks were implemented to validate divider behavior under exceptional operating conditions.

## Key Concepts Demonstrated

* Hardware/software co-design
* Avalon Memory-Mapped communication
* FPGA accelerator integration
* Custom IP core development
* Embedded Linux memory mapping
* HPS-to-FPGA lightweight bridge interfacing
* Register-based hardware communication
* Synchronization through polling and control signals
* Embedded verification and edge-case testing

## Tools and Technologies

* Intel Quartus Prime
* Platform Designer (Qsys)
* Cyclone V SoC FPGA
* Embedded Linux
* C Programming
* VHDL
* Avalon-MM Interface
* Intel LPM Divider IP

## Outcome

The completed system successfully demonstrated reliable communication between the HPS and FPGA fabric while accelerating arithmetic operations using dedicated hardware logic. The project provided practical experience with custom IP integration, embedded memory-mapped communication, and real-world SoC development workflows commonly used in FPGA-based embedded systems and hardware acceleration platforms.
