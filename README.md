# Embedded C Drivers for PIC18 (Layered Architecture)

Reusable Embedded C drivers for the PIC18F4620 microcontroller, organized in layers that separate register-level hardware access from device drivers and application code. The drivers are used in the Proteus simulations in [EmbeddedSimulationProjects](https://github.com/MohamedAyman23/EmbeddedSimulationProjects).

Built with MPLAB X IDE and the XC8 compiler.

## Architecture

| Layer | Folder | Purpose |
| --- | --- | --- |
| Application | `application.c`, `application.h` | Application logic that uses the drivers below |
| ECU layer | `ECU_Layer/` | Drivers for external components, built on the MCAL layer |
| MCAL layer | `MCAL_Layer/` | Register-level access to the microcontroller's peripherals |

### MCAL layer

- **GPIO** (`GPIO/hal_gpio`): pin and port direction, read, write and toggle
- **Interrupts** (`Interrupt/`): external INTx interrupts and interrupt-on-change, with priority support
- **EEPROM** (`EEPROM/hal_eeprom`): read and write the internal data EEPROM
- **Device configuration** (`device_config`): configuration bits and clock settings

### ECU layer

- **LED**: turn on, turn off, toggle
- **Button**: read the button state
- **Relay**: turn on and off
- **DC motor**: move right, move left, stop
- **Seven-segment display**: write a number
- **Keypad**: read a key from a matrix keypad
- **Character LCD**: 4-bit and 8-bit modes, commands, characters, strings, custom characters, and number-to-string helpers

## Example

```c
#include "application.h"

led_t led_1 = { /* port, pin and initial state */ };

int main(void) {
    led_intialize(&led_1);

    while (1) {
        led_toggle(&led_1);
        __delay_ms(200);
    }
    return 0;
}
```

Every driver function returns `Std_ReturnType` (`E_OK` or `E_NOT_OK`), so callers can check for errors.

## Building

Open the folder as a project in MPLAB X IDE, with the XC8 compiler and PIC18F4620 selected, and build it. Load the generated `.hex` file into the microcontroller in Proteus or on hardware.
