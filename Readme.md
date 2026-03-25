# 🔐 Digital Door Unlock System Using Card

A hardware-based **Digital Logic Design project** that implements a secure door unlocking mechanism using a 4-bit binary code comparison — **without using any microcontroller**.

---

## 📌 Overview

This project demonstrates a **digital access control system** where a user enters a 4-bit binary code using push buttons. The system compares this input with a predefined code using a **7485 magnitude comparator**. If the codes match, a **solenoid lock is activated** via a driver IC, unlocking the door.

> ⚡ Entire system is built using **pure digital logic components**, making it ideal for foundational learning in embedded and hardware systems.

---

## 🎯 Key Features

* 🔢 4-bit binary code-based authentication
* ⚙️ Fully hardware-based (no microcontroller used)
* 🔍 Accurate comparison using 7485 comparator
* 🔌 High-current load control via ULN2803
* 🔐 Real-world application: Door locking/unlocking system
* 🎓 Strong educational value for Digital Logic Design students

---

## 🧠 How It Works

### 1️⃣ User Input

* A 4-bit binary code is entered through **push buttons**
* This represents the user's attempt to unlock the door

### 2️⃣ Stored Code

* A predefined 4-bit access code is set using a **DIP switch**

### 3️⃣ Code Comparison

* A **7485 4-bit magnitude comparator** compares:

  * User Input (B)
  * Stored Code (A)

* If both match:

  * `A = B → HIGH (1)`

* Else:

  * Output remains LOW (0)

### 4️⃣ Signal Amplification

* The HIGH output is sent to **ULN2803 Darlington Array**
* This IC amplifies the signal to drive higher current loads

### 5️⃣ Door Unlock Mechanism

* ULN2803 activates a **5V solenoid**
* Solenoid energizes → **Door Unlocks**

---

## 🔄 System Flow

```
User Input (Push Buttons)
        ↓
7485 Comparator (Compare with Stored Code)
        ↓
Match Found? (A = B)
        ↓
ULN2803 Driver Activated
        ↓
Solenoid Energized
        ↓
Door Unlocked 🔓
```

---

## 🛠️ Components Used

| Component          | Description                 |
| ------------------ | --------------------------- |
| 7485 Comparator IC | 4-bit magnitude comparator  |
| ULN2803            | Darlington transistor array |
| DIP Switch         | Stores predefined code      |
| Push Buttons       | User input                  |
| Solenoid (5V)      | Door unlocking mechanism    |
| Breadboard         | Circuit assembly            |
| Resistors          | Circuit stability           |
| LED                | Output indication           |
| Li-ion Cells       | Power source                |
| Connecting Wires   | Circuit connections         |

---

## 💰 Cost Breakdown

| Component          | Cost (PKR) |
| ------------------ | ---------- |
| 7485 Comparator IC | 100        |
| ULN2803            | 100        |
| DIP Switch         | 80         |
| Breadboard         | 500        |
| Push Buttons       | 200        |
| Resistors          | 1          |
| LED                | 10         |
| Li-ion Cells       | 300        |
| Wires              | 300        |

---

## 📊 Observations

* ✔️ Comparator accurately detects matching and non-matching inputs
* ✔️ HIGH output successfully triggers ULN2803
* ✔️ Solenoid activates only when correct code is entered
* ❌ Incorrect input keeps the system locked

### Technical Details:

* Input Range: `0001 – 1111`
* Stored Code Example: `1010`
* Output HIGH Voltage: ~5V
* Solenoid Voltage: 5V DC
* ULN2803 Output Capacity: Up to 500mA per channel

---

## 📚 Applications

* 🏠 Residential & commercial access control
* 🧪 Educational lab experiments
* 🔐 Digital security system prototypes
* ⚙️ Low-cost automation systems
* 🧩 Base model for advanced systems (RFID, password locks, etc.)

---

## 🏁 Conclusion

This project successfully demonstrates how **basic digital logic components** can be used to build a functional and practical security system. It reinforces concepts like:

* Binary comparison
* Logic interfacing
* Hardware-based control systems

> 💡 It proves that even without microcontrollers, efficient and reliable systems can be designed using fundamental digital electronics.

---

## 👨‍💻 Authors

* Muhammad Ziyan Shabbir
* M. Zain Yaqoob
* Malik Abdul Rehman

---

## 📸 Future Improvements

* Add RFID-based authentication
* Integrate microcontroller (Arduino/ESP32)
* Add LCD display for feedback
* Enhance security with multi-bit or password system
* Add buzzer/alarm for incorrect attempts

---

## ⭐ Show Your Support

If you found this project helpful or interesting, consider giving it a ⭐ on GitHub!

---
