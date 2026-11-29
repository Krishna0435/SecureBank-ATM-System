# SecureBank Terminal
### RFID and PIN-Based ATM Transaction Simulator with PC Database Integration

<p align="center">
  An Embedded Banking Simulation System integrating an LPC2148 ARM7 Microcontroller with a Linux-Based Banking Application through UART Serial Communication.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-LPC2148-blue" />
  <img src="https://img.shields.io/badge/Language-Embedded%20C-green" />
  <img src="https://img.shields.io/badge/Platform-Linux-orange" />
  <img src="https://img.shields.io/badge/Communication-UART-red" />
  <img src="https://img.shields.io/badge/Project-Embedded%20Systems-purple" />
</p>

---

## 📌 Overview

**SecureBank Terminal** is an embedded ATM simulation project developed using the LPC2148 ARM7 microcontroller and a Linux-based PC application.

The project demonstrates real-time communication between an embedded hardware system and a PC-based banking application using UART serial communication.

The ATM terminal provides RFID-based card identification and PIN authentication. After successful authentication, users can perform banking operations through a keypad and LCD interface.

The Linux application acts as the banking backend, responsible for validating user credentials, processing transactions, maintaining account balances, and managing transaction history.

## 🎯 Key Features

- RFID-based card identification and validation
- Secure PIN-based user authentication
- LCD-based ATM user interface
- Keypad-based user interaction
- Balance enquiry
- Deposit transaction processing
- Withdrawal transaction processing
- PIN change functionality
- Mini statement generation
- PC-side user database management
- Transaction history logging
- UART-based MCU-to-PC communication

## 🏗️ System Architecture

The project is divided into two independent modules that communicate through a UART serial interface.

```mermaid
flowchart TB
    subgraph MCU["MCU SIDE - LPC2148"]
        A[RFID Reader]
        B[4x4 Keypad]
        C[LPC2148 ARM7]
        D[16x2 LCD]
        E[Buzzer]
        A --> C
        B --> C
        C --> D
        C --> E
    end

    subgraph PC["LINUX SIDE - BANKING APPLICATION"]
        F[UART Interface]
        G[Request Processing]
        H[Authentication]
        I[Banking Operations]
        J[User Database]
        K[Transaction History]
        F --> G
        G --> H
        H --> I
        I --> J
        I --> K
    end

    C <-->|UART Serial Communication| F
```

## ⚙️ Project Modules

### 1. MCU Side – LPC2148

The microcontroller acts as the ATM terminal and handles hardware-level operations.

**Responsibilities:**
- RFID reader interfacing and card identification
- Keypad scanning and PIN entry
- LCD interfacing for displaying information
- Buzzer control for user feedback
- UART initialization and serial communication
- Sending banking requests to the Linux application
- Receiving and displaying server responses

**Technologies:** Embedded C, ARM7, LPC2148, GPIO, UART, LCD and keypad interfacing.

### 2. Linux Side – Banking Application

The Linux application acts as the banking backend and processes requests received from the microcontroller.

**Responsibilities:**
- Serial port initialization and configuration
- Receiving and parsing UART messages
- Card validation and PIN verification
- User account and balance management
- Deposit and withdrawal processing
- PIN modification
- Mini statement generation
- Transaction record management

**Technologies:** C Programming, Linux System Programming, POSIX Serial Communication, File Handling.

## 🔄 System Workflow

1. The ATM terminal starts and waits for an RFID card.
2. The RFID card information is sent to the Linux application.
3. The Linux application validates the card.
4. After successful card validation, the user enters a PIN.
5. The PIN is transmitted to the Linux application for authentication.
6. On successful authentication, the ATM menu is displayed.
7. The user selects a banking operation using the keypad.
8. The LPC2148 sends the corresponding transaction request through UART.
9. The Linux application processes the request and updates the account data when appropriate.
10. The response is transmitted back to the LPC2148 and displayed on the LCD.

## 📡 UART Communication Protocol

Communication between the LPC2148 and Linux application is implemented using structured messages with start and end delimiters.

**Card Validation**

Request:
```text
#CARD:12345678$
```

Response:
```text
@OK#VALID_CARD$
```

**Login Authentication**

Request:
```text
#CARD:12345678#PIN:1234$
```

Response:
```text
@OK#LOGIN_SUCCESS$
```

**Balance Enquiry**

Request:
```text
#TXN:BALANCE#REQ$
```

Response:
```text
@OK#BALANCE:6200.00$
```

**Deposit**

Request:
```text
#TXN:DEPOSIT#AMOUNT:1000$
```

**Withdrawal**

Request:
```text
#TXN:WITHDRAW#AMOUNT:500$
```

**Mini Statement**

Request:
```text
#MINISTMT#REQ$
```

## 🧰 Hardware Requirements

| Component | Purpose |
|---|---|
| LPC2148 Development Board | Main controller |
| RFID Reader | Card identification |
| RFID Cards | User identification |
| 16x2 LCD | User interface |
| 4x4 Matrix Keypad | PIN and menu input |
| Buzzer | Audio feedback |
| MAX232 / USB-UART | Serial communication |
| Linux PC | Banking backend |

## 💻 Software Requirements

| Software / Technology | Purpose |
|---|---|
| Embedded C | MCU firmware |
| Linux C | PC application |
| Keil µVision | LPC2148 development |
| GCC | Linux application compilation |
| Linux OS | Backend execution |
| UART / POSIX termios | Serial communication |

## 📂 Repository Structure

```text
SecureBank-ATM-System/
│
├── Linux_Side/
│   ├── main.c
│   ├── uart.c
│   ├── uart.h
│   └── Database files
│
├── MCU_Side/
│   ├── secure_main.c
│   ├── lcd.c
│   ├── lcd.h
│   ├── uart.c
│   ├── uart.h
│   ├── keypad files
│   ├── delay files
│   └── Other peripheral drivers
│
└── README.md
```

*Note: The structure above describes the logical organization. Actual filenames may vary according to the uploaded source files.*

## 🚀 Project Highlights

- Integration of an ARM7-based embedded controller with a Linux application.
- Bidirectional UART communication between hardware and PC.
- Separation of hardware control and banking application logic.
- File-based user account and transaction management.
- Practical implementation of embedded C and Linux system programming concepts.

## 🔮 Future Enhancements

- Encrypted communication between MCU and PC.
- Improved transaction recovery and data integrity.
- Database integration using SQLite.
- Interrupt-driven UART communication.
- Improved authentication and session timeout handling.
- Integration with a real banking backend in a controlled test environment.

## 👨‍💻 Author

**Krishna**

Embedded Systems | ARM7 | LPC2148 | Embedded C | Linux System Programming

---

<p align="center">
  <b>SecureBank Terminal</b><br>
  Embedded Hardware Meets Linux Banking Software
</p>
