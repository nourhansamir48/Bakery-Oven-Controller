# Bakery Oven Controller

This is an embedded systems project for controlling a bakery electric oven using Arduino. The system is designed to monitor the oven temperature, control the heating process, and keep the baking cycle safe.

## How It Works

The operator enters the required temperature and baking time using a keypad. Three temperature sensors are used to monitor the hot air at different locations inside the oven.

Based on the temperature readings, the system controls the heating elements and fan to maintain the required temperature.

If the temperature gets too high, the system stops heating and reverses the fan direction to remove hot air from the oven.

The door remains locked during baking and can only be opened after the baking cycle and the required ventilation process are completed.

## Main Features

- Temperature monitoring using three sensors.
- Temperature and baking time entry through a keypad.
- Automatic control of up to three heating elements.
- Fan control for heating and cooling.
- Overheat protection.
- Door locking during the baking cycle.
- Ventilation before opening the oven door.
- LCD display for temperature, time, and system status.
- Buzzer notification when baking is completed.

## Tools

- Arduino
- Proteus Design Suite
- Arduino IDE

## Project Structure

- `Arduino/` - Source code and Arduino files.
- `Proteus/` - Circuit design and simulation files.
- `Screenshots/` - Simulation screenshots and test results.
- `Documentation/` - Project report and documentation.

## Project Phases

**Phase 1:** Temperature monitoring and heating control.

**Phase 2:** Overheat protection, cooling, ventilation, and door safety.

## Current Status

Project setup is complete. Circuit design, programming, and simulation will be documented as development progresses.
