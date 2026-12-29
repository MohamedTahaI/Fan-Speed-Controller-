# Fan Speed Controller

An embedded fan speed controller for the ATmega32 microcontroller, written in C. It reads the temperature from an LM35 sensor through the ADC, controls a DC fan's speed using PWM, and shows the temperature and fan speed on an LCD. The circuit is designed and simulated in Proteus.

## Features

- Temperature sensing with the LM35 sensor through the ADC
- DC fan speed control using PWM
- Live display of the temperature and fan speed on an LCD
- Modular driver design: separate modules for ADC, PWM, GPIO, LCD, DC motor, and LM35
- Full Proteus simulation project included
  
## Circuit Schematic

![Circuit Schematic](docs/schematic.png)

The circuit is built around an ATmega32 microcontroller, with the following components:

- **LM35** temperature sensor connected to ADC channel **PA0 (ADC0)**.
- **L293D** motor driver that controls the DC fan. The ATmega32 drives its inputs and enable pin, and the enable pin receives the PWM signal to set the speed.
- **16x2 LCD** (HD44780-compatible) that displays the temperature and fan speed.
- A **DC motor** (fan) driven through the L293D.
  
## Hardware Components

- Microcontroller: ATmega32
- LM35 temperature sensor
- DC motor (fan)
- LCD display
- Power supply

## Tech Stack

- **Language:** C
- **MCU:** ATmega32 (AVR)
- **IDE:** Eclipse (`Project_Eclipse_WS`)
- **Simulation:** Proteus

## Project Structure

```
Fan Speed Controller/
├── Project_Eclipse_WS/
│   └── FanController/
│       ├── Debug/                       # Build output (generated)
│       ├── adc.c / adc.h                # ADC driver
│       ├── pwm.c / pwm.h                # PWM driver
│       ├── gpio.c / gpio.h              # GPIO driver
│       ├── lcd.c / lcd.h                # LCD driver
│       ├── lm35_sensor.c / .h           # LM35 temperature sensor driver
│       ├── dc_motor.c / .h              # DC motor driver
│       ├── application_FanController.c  # Application logic
│       ├── common_macros.h              # Common macros
│       └── std_types.h                  # Standard type definitions
└── Proteus/
    └── Fan Speed Controller.pdsprj      # Proteus simulation project
```

## Getting Started

### Prerequisites

- Eclipse IDE with an AVR toolchain (or `avr-gcc`)
- Proteus

### Build

1. Open Eclipse and import the project from `Project_Eclipse_WS/`.
2. Build the project to generate the `.hex` file.

### Run the Simulation

1. Open `Proteus/Fan Speed Controller.pdsprj` in Proteus.
2. Load the generated `.hex` file into the ATmega32.
3. Run the simulation and change the LM35 temperature to see the fan speed and LCD update.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
