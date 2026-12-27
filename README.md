# Arduino Calculator 

A simple Arduino-powered calculator built using an Arduino Uno R3, a 4×4 matrix keypad, and a 16×2 LCD display.

## About the Project

After taking a break from robotics and electronics, I decided to get back into hardware development. Rather than immediately jumping into another complex robotics project, I wanted to start with something basic and a little different from the kind of projects I usually work on.

That led to **Calculator**.

Most of my previous work has involved robotics, programming, and more complex systems, so this project was an opportunity to revisit the fundamentals of electronics and embedded programming. It is a relatively simple build, but it brings together hardware interfacing, input processing, and Arduino C++ programming in one interactive device.

The calculator allows users to enter two numbers through a 4×4 matrix keypad, select an arithmetic operation, and view the result on a 16×2 LCD screen.

## Features

- Addition, subtraction, multiplication, and division.
- Decimal number support.
- Division-by-zero protection.
- Interactive 4×4 matrix keypad input.
- Real-time LCD display feedback.
- Automatic reset for new calculations.

## Hardware Components

| Component | Quantity |
|---|---:|
| Arduino Uno R3 | 1 |
| 4×4 Matrix Keypad | 1 |
| 16×2 LCD with I²C Interface | 1 |
| Mini Breadboard | 1 |
| Male-to-Male Jumper Wires | As required |
| Male-to-Female Jumper Wires | As required |
| Resistor Kit | 1 |

## Software & Libraries

- Arduino IDE
- Arduino C++
- Keypad Library
- LiquidCrystal I2C Library

## How It Works

1. Enter the first number using the keypad.
2. Select an arithmetic operator.
3. Enter the second number.
4. The Arduino processes the inputs and performs the calculation.
5. The LCD displays the final result.
6. Reset the calculator to start another calculation.

## Learning Objectives

Through this project, I aim to revisit and strengthen my understanding of:

- Arduino programming and embedded C++.
- Matrix keypad interfacing.
- LCD communication using I²C.
- Digital input processing.
- Variables, functions, and conditional statements.
- Integrating electronic hardware with software logic.
- Handling mathematical edge cases.

## Future Improvements

- Scientific calculator functions.
- Calculation history.
- Memory functions.
- Improved user interface.
- Additional mathematical operations.

## Final Thoughts

This project isn't intended to be particularly complex. It's about getting back into building things, revisiting the fundamentals, and enjoying the process of working with hardware again.

Sometimes, starting small is exactly what you need to get moving again.
