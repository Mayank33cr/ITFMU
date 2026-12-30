ITFMU — Industrial Telemetry and Fault Monitoring System

Bare-metal embedded firmware for industrial telemetry and fault monitoring built on the STM32F103C8Tx microcontroller using C, STM32CubeMX, and the STM32 HAL library.

Target & Toolchain

- MCU: STM32F103C8Tx (Arm Cortex-M3)
- Language: C
- Configuration & Build: STM32CubeMX (ITFMU.ioc), STM32CubeIDE, STM32 HAL
- Linker Script: STM32F103C8TX_FLASH.ld
- Simulation: Wokwi (wokwi.toml)



Build & Run

1. Open STM32CubeIDE and import the project from ~/Developer/ITFMU (File -> Open Projects from File System...).
2. Build the Debug configuration to generate the firmware binary.
3. Flash to an STM32F103C8Tx board or launch the simulation using wokwi.toml.

Roadmap

- Deterministic sensor sampling using hardware timers and DMA
- Structured telemetry framing over UART with timestamps and checksums
- Host-side logging and parsing service on Embedded Linux
