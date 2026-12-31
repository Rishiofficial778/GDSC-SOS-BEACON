# GDSC-SOS-BEACON
# 🚨 GDSC SOS Beacon – ESP32 Emergency Signalling System

## 1. Project Description

The **SOS Beacon** is an emergency signalling system developed using an ESP32 microcontroller, an LED, and a push button. It generates visual emergency signals using the internationally recognised SOS Morse code (`... --- ...`).

The LED blinks in different patterns to communicate emergency signals. A push button allows the user to switch between four operating modes: SOS mode, slow blinking mode, fast blinking mode, and OFF mode.

The project uses the `millis()` function instead of `delay()` to control LED timing, making the system non-blocking and allowing the ESP32 to perform other tasks simultaneously.

## 2. Objective

The main objectives of this project are:

- To understand the basics of ESP32 microcontroller programming.
- To generate an SOS emergency signal using Morse code.
- To interface an LED and push button with the ESP32.
- To implement multiple operating modes using a single push button.
- To understand non-blocking programming using the `millis()` function.
- To simulate and test an embedded system using Wokwi.

## 3. Components Required

| Sl. No. | Component | Quantity |
|---|---|---|
| 1 | ESP32 DevKit V1 | 1 |
| 2 | LED | 1 |
| 3 | 220Ω Resistor | 1 |
| 4 | Push Button | 1 |
| 5 | Breadboard | 1 |
| 6 | Jumper Wires | As required |

## 4. Circuit Connections

The circuit is built using an ESP32 DevKit V1.

### LED Connections

- LED Anode (positive/long leg) → 220Ω resistor → GPIO 2.
- LED Cathode (negative/short leg) → GND.

### Push Button Connections

- One terminal of the push button → GPIO 4.
- Other terminal of the push button → GND.
- The button pin is configured using `INPUT_PULLUP` in the code.

### Pin Configuration

| Component | ESP32 Pin |
|---|---|
| LED | GPIO 2 |
| Push Button | GPIO 4 |
| Ground | GND |

## 5. Working Principle

The ESP32 controls the LED according to the selected operating mode.

Initially, the system starts in SOS mode. The LED produces the Morse code SOS pattern using short flashes (dots) and long flashes (dashes).

Whenever the user presses the push button, the system changes to the next operating mode.

The `millis()` function is used to calculate elapsed time and control the blinking intervals without blocking the execution of the program.

A debounce mechanism is also implemented to prevent a single button press from being detected multiple times.

## 6. Four Operating Modes

The system has four operating modes:

### Mode 1 – SOS Mode

- Generates the emergency SOS signal.
- Uses Morse code (`... --- ...`).
- Three short flashes represent S.
- Three long flashes represent O.
- Repeats the SOS pattern continuously.

### Mode 2 – Slow Blink Mode

- LED turns ON and OFF at a slow interval.
- Provides a regular visual indication.
- Blinking interval: approximately 700 milliseconds.

### Mode 3 – Fast Blink Mode

- LED blinks rapidly.
- Provides a faster visual indication.
- Blinking interval: approximately 150 milliseconds.

### Mode 4 – OFF Mode

- LED remains OFF.
- No blinking signal is generated.
- Pressing the button again returns the system to SOS mode.

**Mode Sequence:**

`SOS → Slow Blink → Fast Blink → OFF → SOS`

## 7. Instructions to Run the Project

Follow these steps to run the project using Wokwi:

1. Open the Wokwi simulation link provided below.
2. Wait for the ESP32 circuit to load.
3. Click the green **Start Simulation** button.
4. Observe the LED blinking in SOS mode.
5. Click the push button to change the operating mode.
6. Observe the LED in slow blink mode.
7. Press the button again to activate fast blink mode.
8. Press the button again to switch OFF the LED.
9. Press once more to return to SOS mode.

## 8. Wokwi Simulation Link

**Live Project Simulation:**

[Click here to open and run the SOS Beacon project in Wokwi](https://wokwi.com/projects/484130282826464257)

The simulation allows users to test the ESP32 circuit, LED blinking patterns, and push-button mode switching directly in a web browser.

## 9. Conclusion

The SOS Beacon project demonstrates how an ESP32 microcontroller can be used to develop a simple emergency signalling system. It provides practical experience with GPIO interfacing, Morse code generation, push-button control, and non-blocking programming using `millis()`.

This project helps build a strong foundation in embedded systems and introduces the basic concepts required for developing more advanced IoT and emergency alert applications.
