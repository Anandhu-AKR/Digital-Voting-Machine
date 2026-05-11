# 🗳 Digital Voting Machine

An Embedded Systems based Digital Voting Machine developed using Embedded C and simulated in Proteus.

---

## 📌 Project Overview

This project demonstrates the working of an Electronic Voting Machine (EVM) using a microcontroller.  
The system allows users to cast votes securely for different candidates and provides vote indication using LEDs.

The project is useful for:

- Embedded systems learning
- Microcontroller interfacing practice
- Digital electronics understanding
- Academic mini projects
- Proteus simulation practice

---

## 🚀 Features

✅ Multiple candidate voting system  
✅ One vote per button press  
✅ LED vote indication  
✅ Embedded C programming  
✅ Proteus simulation support  
✅ Simple and beginner-friendly design  
✅ Push button interfacing  
✅ Digital output indication  

---

## 🛠 Technologies Used

- Embedded C
- PIC Microcontroller Programming
- Proteus Design Suite
- Digital Electronics

---

## 📂 Repository Structure

```text
Digital-Voting-Machine/
│
├── digital_voting_machine.c      # Embedded C source code
├── New Project.pdsprj            # Proteus project file
├── schematic.png                 # Circuit diagram
└── README.md                     # Project documentation
```

---

## 🔌 Components Used

| Component | Purpose |
|---|---|
| PIC Microcontroller | Main controller |
| Push Buttons | Vote input |
| LEDs | Vote indication |
| Resistors | Current limiting |
| Power Supply | Circuit powering |
| Proteus Software | Simulation |

---

## ⚙ Working Principle

1. User presses a button corresponding to a candidate.
2. Microcontroller detects the button press.
3. Vote count increases for that candidate.
4. LED indication confirms successful voting.
5. System waits until button release to avoid multiple counts.

---

## 🖥 Circuit Diagram

Add your schematic image file named:

```text
schematic.png
```

Then GitHub will automatically display it below.

![Circuit Diagram](schematic.png)

---

# 💻 Embedded C Source Code

```c
#include <pic18.h>

// Delay Function
void delay() {
    int i, j;

    for(i = 0; i < 500; i++) {
        for(j = 0; j < 500; j++) {
        }
    }
}

int candidate1 = 0;
int candidate2 = 0;
int candidate3 = 0;

void main() {

    TRISB = 0x07;   // RB0, RB1, RB2 as INPUT
    TRISD = 0x00;   // PORTD as OUTPUT

    PORTD = 0x00;

    while(1) {

        // Candidate 1 Vote
        if(RB0 == 1) {

            candidate1++;

            PORTD = 0x01;

            delay();

            PORTD = 0x00;

            while(RB0 == 1);
        }

        // Candidate 2 Vote
        if(RB1 == 1) {

            candidate2++;

            PORTD = 0x02;

            delay();

            PORTD = 0x00;

            while(RB1 == 1);
        }

        // Candidate 3 Vote
        if(RB2 == 1) {

            candidate3++;

            PORTD = 0x04;

            delay();

            PORTD = 0x00;

            while(RB2 == 1);
        }
    }
}
```

---

# 🧠 Code Explanation

## 🔹 TRIS Registers

```c
TRISB = 0x07;
```

Configures:

- RB0 → Input
- RB1 → Input
- RB2 → Input

Used for push buttons.

---

```c
TRISD = 0x00;
```

Configures PORTD as output.

Used for LEDs.

---

## 🔹 Vote Counting

```c
candidate1++;
```

Increments vote count for Candidate 1.

Similarly for other candidates.

---

## 🔹 LED Indication

```c
PORTD = 0x01;
```

Turns ON LED connected to RD0.

```c
PORTD = 0x02;
```

Turns ON LED connected to RD1.

```c
PORTD = 0x04;
```

Turns ON LED connected to RD2.

---

## 🔹 Button Debouncing / Vote Protection

```c
while(RB0 == 1);
```

Waits until button release.

Prevents multiple votes from a single press.

---

# ▶ How to Run the Project

## Step 1

Open Proteus project file:

```text
New Project.pdsprj
```

---

## Step 2

Compile the Embedded C code.

---

## Step 3

Generate HEX file.

---

## Step 4

Load HEX file into PIC microcontroller in Proteus.

---

## Step 5

Run simulation.

---

# ✅ Expected Output

- Pressing Button 1:
  - Candidate 1 vote count increases
  - LED 1 glows

- Pressing Button 2:
  - Candidate 2 vote count increases
  - LED 2 glows

- Pressing Button 3:
  - Candidate 3 vote count increases
  - LED 3 glows

---

# 🎯 Applications

- Electronic Voting Machine demonstration
- Embedded systems projects
- Academic mini projects
- Microcontroller learning
- Digital electronics lab

---

# 📚 Learning Outcomes

Through this project, you can learn:

- GPIO interfacing
- Embedded C programming
- Button interfacing
- LED interfacing
- PIC microcontroller basics
- Digital logic implementation
- Proteus simulation

---

# 🔮 Future Improvements

✅ LCD display for vote count  
✅ Password protected admin mode  
✅ EEPROM vote storage  
✅ Fingerprint authentication  
✅ IoT-based voting monitoring  
✅ Buzzer indication system  
✅ Result display system  

---

# 👨‍💻 Author

AKR  
Embedded Systems Student

---

# ⭐ GitHub Repository

If you found this project useful, give it a ⭐ on GitHub.
