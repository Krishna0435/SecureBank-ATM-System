# SecureBank ATM System

## Project Overview
SecureBank is an embedded ATM simulation project that integrates an LPC2148 microcontroller with a Linux-based banking application through UART serial communication.

The system provides RFID-based card identification, PIN authentication, and basic ATM banking operations.

## Project Architecture

The project consists of two main modules:

### 1. MCU Side – LPC2148
- RFID card identification
- PIN entry using a 4x4 keypad
- LCD display interface
- UART communication with Linux
- ATM menu and user interaction
- Deposit, withdrawal, balance enquiry and mini statement requests

### 2. Linux Side – PC Application
- Receives requests from the LPC2148 through UART
- Validates card details and PIN
- Manages user account information
- Processes banking transactions
- Maintains transaction history
- Sends responses to the microcontroller

## Features
- RFID-based card validation
- PIN-based authentication
- Balance enquiry
- Cash deposit simulation
- Cash withdrawal simulation
- PIN change
- Mini statement
- UART-based communication between MCU and Linux

## Hardware Requirements
- LPC2148 Development Board
- RFID Reader and RFID Cards
- 16x2 LCD
- 4x4 Matrix Keypad
- Buzzer
- MAX232 / USB-to-UART interface
- Computer running Linux

## Software Requirements
- Embedded C
- Linux C Programming
- Keil uVision
- UART Serial Communication
- Linux operating system

## Repository Structure

```text
SecureBank-ATM-System/
|
|-- Linux_Side/
|   |-- Linux application source files
|
|-- MCU_Side/
|   |-- LPC2148 firmware source files
|
|-- README.md
```

## Communication Protocol
The LPC2148 and Linux application exchange structured messages through UART using start and end delimiters.

Example:

```text
#CARD:12345678$
@OK#VALID_CARD$
```

## Project Objective
To develop an embedded banking simulation system that demonstrates microcontroller programming, UART communication, Linux system programming, and integration between embedded hardware and a PC-based application.

## Author
SecureBank ATM System – Embedded Systems Project
