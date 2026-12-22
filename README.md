# STM32 Blue Pill LED Blink (Register Level)

Blinks the on-board LED of an STM32F103C8 "Blue Pill" board by writing directly to the microcontroller's registers. No HAL, no Arduino library, no operating system. Every register address and bit comes from ST's reference manual, RM0008.

A port of this project to the STM32F411 Black Pill is [here](https://github.com/mayowa248/stm32-blackpill-blink-register-level).

## Hardware

| Part | Details |
|---|---|
| Board | STM32F103C8 "Blue Pill" (Arm Cortex-M3) |
| LED | On-board LED on pin **PC13**, active-low (lights when the pin is low) |
| Debugger | ST-Link V2, connected over SWD |

ST-Link to Blue Pill wiring:

| ST-Link | Blue Pill |
|---|---|
| 3.3V | 3V3 |
| GND | GND |
| SWDIO | SWDIO |
| SWCLK | SWCLK |

The board is powered from the ST-Link's 3.3V pin, so no USB cable is connected to the Blue Pill.

## How it works

The program does three things:

1. **Turns on the clock for GPIO port C.** On STM32 chips, every peripheral's clock is off after reset to save power, and a peripheral with no clock ignores its registers. Port C sits on the APB2 bus, so its clock switch is bit 4 (IOPCEN) of the RCC's APB2 clock-enable register.
2. **Sets PC13 as an output.** After reset, every pin is a floating input. PC13's four configuration bits in GPIOC_CRH are cleared, then set to `0010`: general-purpose output, push-pull, maximum speed 2 MHz.
3. **Toggles PC13 forever.** Bit 13 of GPIOC_ODR is flipped with XOR, followed by a delay, in an endless loop.

The chip runs on its internal 8 MHz oscillator (HSI), the default after reset, so no clock configuration is needed. The delay is a simple counting loop, so the blink rate is approximate.

## Registers used

| Register | Address | Bits changed | Purpose |
|---|---|---|---|
| RCC_APB2ENR | 0x40021018 | Bit 4 (IOPCEN) set to 1 | Enable the clock for GPIO port C |
| GPIOC_CRH | 0x40011004 | Bits 23:20 (CNF13, MODE13) set to `0010` | Configure PC13 as push-pull output, 2 MHz |
| GPIOC_ODR | 0x4001100C | Bit 13 toggled | Drive PC13 high or low |

Each address is the peripheral's base address plus the register's offset:

- RCC base 0x40021000 + offset 0x18 = 0x40021018
- GPIO port C base 0x40011000 + offset 0x04 = 0x40011004
- GPIO port C base 0x40011000 + offset 0x0C = 0x4001100C

Sources in **RM0008** (STM32F101xx to F107xx reference manual):

- Table 3, register boundary addresses: peripheral base addresses and buses
- Section 7.3.11, RCC register map (Table 18): RCC register offsets and bit names
- Section 9.5, GPIO and AFIO register maps (Table 59): GPIO register offsets and bit fields

## Building and flashing

Tools: STM32CubeIDE 2.3.0 (GCC toolchain `arm-none-eabi-gcc`), ST-Link V2.

1. In STM32CubeIDE, use **File > Import > General > Existing Projects into Workspace** and select this folder.
2. Build the project. The program is about 670 bytes of Flash.
3. Connect the ST-Link as shown above.
4. Right-click the project, then **Debug As > STM32 C/C++ Application**. The program is written to Flash and pauses at `main`.
5. Press Resume (F8) to let the program run. The LED blinks.

The program stays in Flash, so the board keeps blinking whenever it is powered.

## Project structure

| Path | Contents |
|---|---|
| `Src/main.c` | The blink program |
| `Startup/startup_stm32f103c8tx.s` | Startup code: vector table and reset handler |
| `STM32F103C8TX_FLASH.ld` | Linker script: Flash at 0x08000000 (64 KB), RAM at 0x20000000 (20 KB) |

## What I learned

- **Peripheral clocks are off after reset.** A peripheral with no clock ignores its registers, so the LED pin could not be controlled until GPIO port C's clock was enabled. I found the right switch by checking which bus port C is on (APB2, from Table 3 in RM0008) and then finding its enable bit (IOPCEN, bit 4) in the RCC register map.
- **Every register address is a base address plus an offset.** I traced each address in the code back to the reference manual.
- **How register access works in C.** A register address is cast to a `volatile uint32_t` pointer and dereferenced, so it can be read and written like a variable. `volatile` stops the compiler from skipping reads and writes to hardware.
- **Flash stores the program; registers control the hardware.** With STM32CubeProgrammer, I compared Flash before and after flashing. The first page changed from erased `FFFFFFFF` to my program's vector table (initial stack pointer 0x20005000, reset handler 0x080001E1, where the odd address marks Thumb code).
- **Stepping through the code on real hardware.** In the debugger, the LED came on right after the pin was configured as an output (ODR bit 13 starts at 0, and the LED is active-low), then changed state at each toggle.
