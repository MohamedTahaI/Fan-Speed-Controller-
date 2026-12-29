# Fan Speed Controller

An embedded fan speed controller for the ATmega32 microcontroller, written in C. It reads the temperature from an LM35 sensor through the ADC, controls a DC fan's speed using PWM, and shows the temperature and fan speed on an LCD. The circuit is designed and simulated in Proteus.

## Features

- Temperature sensing with the LM35 sensor through the ADC
- DC fan speed control using PWM
- Live display of the temperature and fan state (ON/OFF) on an LCD
- Modular driver design: separate modules for ADC, PWM, GPIO, LCD, DC motor, and LM35
- Full Proteus simulation project included
  
## Circuit Schematic

![Circuit Schematic](schematic.png)

The circuit is built around an ATmega32 microcontroller, with the following components:

- **LM35** temperature sensor connected to ADC channel **PA2 (ADC2)**.
- **L293D** motor driver that controls the DC fan. The ATmega32 drives its inputs and enable pin, and the enable pin receives the PWM signal to set the speed.
- **16x2 LCD** (HD44780-compatible) that displays the temperature and fan state.
- A **DC motor** (fan) driven through the L293D.
  
## Fan Speed Levels

| Temperature | Fan speed (PWM duty cycle) |
|---|---|
| Below 30 °C | Off |
| 30 – 59 °C | 25% |
| 60 – 89 °C | 50% |
| 90 – 119 °C | 75% |
| 120 °C and above | 100% |

## Pin Mapping

| Signal | Pin |
|---|---|
| LM35 output | PA2 (ADC2) |
| Motor direction IN1 / IN2 | PB0 / PB1 |
| PWM to L293D EN1 | PB3 (OC0) |
| LCD RS / E | PD0 / PD2 |
| LCD D0 – D7 | PC0 – PC7 |

## Hardware Components

- Microcontroller: ATmega32
- LM35 temperature sensor
- DC motor (fan)
- LCD display
- Power supply

## Tech Stack

- **Language:** C
- **MCU:** ATmega32 (AVR)
- **Clock:** 1 MHz
- **ADC reference:** internal 2.56 V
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

1. In Eclipse, create a new AVR C project for the `atmega32` with a clock frequency of 1000000 Hz.
2. Add the source files from `Fan Speed Controller/Project_Eclipse_WS/FanController/`.
3. Build the project.

### Run the Simulation

1. Open `Fan Speed Controller/Proteus/Fan Speed Controller.pdsprj` in Proteus.
2. Double-click the ATmega32 and set **Program File** to your build output, or to the prebuilt `Debug/FanController.elf`.
3. Run the simulation and change the LM35 temperature to see the fan speed and LCD update.

