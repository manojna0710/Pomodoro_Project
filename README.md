# Arduino-Based Pomodoro Timer (Custom PCB Project)

This is a standalone embedded systems project where I designed and built a Pomodoro timer using an Arduino Uno, taking it through the complete workflow from idea → breadboard prototype → fully functional custom PCB implementation.

The main objective of this project was to deeply understand embedded timing systems, hardware–software interaction, non-volatile memory usage, and full-system integration, rather than just writing a basic Arduino sketch.

 Features & Capabilities
 Interrupt-driven timing system

Implements a hardware timer interrupt–based time base instead of using blocking delays. This allows the system to maintain accurate timing while simultaneously handling user input, display updates, and mode logic.

Real-time non-blocking system design

The firmware is structured so that the microcontroller can:

1) continuously track elapsed time

2) scan and respond to button presses

3) update the LCD display

4) manage work/break/setup modes without freezing or waiting, demonstrating non-blocking embedded logic design.

## Customizable focus & break intervals

- Includes a dedicated setup/configuration mode where the user can:

1) increase or decrease focus time

2) increase or decrease break time
   
  using physical buttons, allowing full user control without reprogramming.
  

## Non-volatile memory storage (EEPROM)

User-defined time settings are stored in the microcontroller’s EEPROM, ensuring that values are retained even after power-off or reset, making the device function like a real standalone product.


## Multi-button hardware user interface

- Uses multiple push buttons for:

1) navigation

2) control
 
3) value adjustment
   
  Button inputs are handled through software state logic and debouncing concepts to ensure reliable operation.
  

## LCD-based visual interface

- A character LCD is used to display:

1) countdown timer

2) current operating mode (work/break/setup)

3) configuration screens
   
  with continuous real-time updates.
  

## Custom PCB design & hardware build

The complete circuit was designed and transitioned from a breadboard prototype to a custom standalone PCB, integrating the microcontroller, display, buttons, and supporting components into a compact hardware system.


## System Overview

1) Hardware timer interrupt generates the system time base

2) Main loop handles UI logic, button scanning, and display updates

3) EEPROM is accessed during startup and configuration changes

4) The LCD provides real-time system feedback to the user

  This structure separates time-critical operations from application logic, reflecting real embedded system design practices.


# What I Learned

1) Configuring and using hardware timers and interrupts

2) Designing non-blocking firmware architectures

3) Implementing EEPROM-based persistent storage

4) Debugging combined hardware + firmware issues

5) Understanding real-world signal, timing, and integration problems

6) Complete PCB design, testing, and validation workflow
