
# 💻 Practical 01 — Understanding Computer Hardware, Software and System Specifications

<p align="center">
  <img src="https://img.shields.io/badge/Module-Computer%20Fundamentals-blue?style=for-the-badge" alt="Computer Fundamentals">
  <img src="https://img.shields.io/badge/Practical-01-purple?style=for-the-badge" alt="Practical 01">
  <img src="https://img.shields.io/badge/OS-Windows%2011-0078D4?style=for-the-badge&logo=windows" alt="Windows 11">
  <img src="https://img.shields.io/badge/Level-Beginner-green?style=for-the-badge" alt="Beginner">
</p>

## 📌 1. Overview

A computer is an electronic device that accepts data, processes it according to instructions, stores information, and produces meaningful output.

Before learning advanced topics such as Operating Systems, Linux, Computer Networks, DBMS, Routing and Algorithms, it is important to understand how a computer works and what its major components do.

In this practical, we explore the basic components of a computer and use Windows Command Prompt (CMD) and Task Manager to inspect the system configuration.

**Practical type:** Theory + Hands-on  
**Operating System:** Windows 11  
**Tools Used:** Command Prompt, Task Manager, File Explorer  
**Documentation:** Word document with practical screenshots

---

## 🎯 2. Objectives

By completing this practical, we should be able to:

- Understand the basic working principle of a computer.
- Identify the major hardware components.
- Differentiate between hardware and software.
- Understand the roles of CPU, RAM, ROM, cache and storage.
- Understand the basic Input–Process–Output cycle.
- Identify basic computer specifications.
- Execute introductory Windows CMD commands.
- Understand the purpose of running processes.
- Relate computer fundamentals to Operating Systems and other computer science subjects.

---

## 📚 3. Theory and Concepts

### 3.1 What is a Computer?

A computer is an electronic programmable machine that accepts input, processes data, stores information and produces output.

A computer performs four major operations:

| Operation | Meaning | Example |
|---|---|---|
| Input | Receives data | Typing using a keyboard |
| Processing | Performs operations on data | CPU calculating a result |
| Storage | Saves data and instructions | Saving a document |
| Output | Presents processed information | Displaying results on a monitor |

**Example:**

When we calculate 10 + 20 using a calculator application:

1. Input: We enter 10 + 20.
2. Processing: The CPU executes the required instructions.
3. Output: The result 30 is displayed.
4. Storage: The result can optionally be saved.

This is called the Input–Process–Output (IPO) cycle.

### 3.2 Hardware

Hardware refers to the physical components of a computer that we can see and touch.

Examples:

- Keyboard
- Mouse
- Monitor
- CPU
- RAM
- Hard Disk
- SSD
- Motherboard
- Graphics Card
- Network Interface Card

Hardware is responsible for performing the physical operations required by a computer.

### 3.3 Software

Software is a collection of programs and instructions that tells computer hardware what to do.

Software cannot be physically touched.

There are two major categories:

**A. System Software**

System software manages computer hardware and provides a platform for applications.

Examples:
- Windows
- Linux
- macOS
- Device drivers

**B. Application Software**

Application software helps users perform specific tasks.

Examples:
- Google Chrome
- Microsoft Word
- Visual Studio Code
- VLC Media Player
- Calculator

**Remember:**

Hardware is the physical equipment, whereas software contains the instructions that operate on the hardware.

### 3.4 Central Processing Unit (CPU)

The CPU is commonly called the brain of the computer because it executes program instructions and performs calculations.

Its important components include:

| Component | Function |
|---|---|
| ALU (Arithmetic Logic Unit) | Performs arithmetic and logical operations |
| CU (Control Unit) | Coordinates and controls instruction execution |
| Registers | Hold small amounts of data and instructions for immediate CPU use |

**Example:**

For an arithmetic operation such as 5 + 3:

- The CPU processes the instruction.
- The ALU performs the addition.
- The result is made available to the program.

Important CPU specifications include:

- Processor model
- Clock speed
- Number of cores
- Number of logical processors
- CPU architecture

**What is a CPU core?**

A core is an individual processing unit inside a CPU. Multiple cores allow a processor to execute multiple instruction streams concurrently.

**What is clock speed?**

Clock speed indicates how many clock cycles a processor performs per second. It is commonly measured in GHz.

Clock speed alone does not determine overall processor performance.

### 3.5 RAM (Random Access Memory)

RAM is the computer's primary working memory.

It temporarily stores data and instructions that are actively being used by programs.

Characteristics:

- Volatile memory: contents are normally lost when power is removed.
- Provides fast access to active data.
- Supports multitasking.
- More available RAM can help a computer run multiple applications smoothly.

**Example:**

When we open a browser, its active program data is loaded into memory so the CPU can work with it.

### 3.6 ROM (Read-Only Memory)

ROM is a type of non-volatile memory that retains its contents without continuous power.

It is used to store firmware and other essential instructions.

Modern computers commonly use flash-based firmware storage, so not every firmware implementation is literally read-only.

### 3.7 Cache Memory

Cache is a small, high-speed memory used to keep frequently needed data and instructions close to the CPU.

Its purpose is to reduce the time required to access frequently used information.

Common cache levels:

- L1 Cache
- L2 Cache
- L3 Cache

Generally, L1 is the smallest and fastest cache level, while L3 is usually larger.

### 3.8 HDD and SSD

HDD and SSD are secondary storage devices used to store operating systems, applications and personal files.

| Feature | HDD | SSD |
|---|---|---|
| Full form | Hard Disk Drive | Solid State Drive |
| Technology | Magnetic storage | Flash memory |
| Moving parts | Yes | No |
| Speed | Generally slower | Generally faster |
| Durability | More sensitive to physical shock | No moving mechanical parts |
| Cost per GB | Generally lower | Generally higher |

**Example:**

When we save a document, it is stored on a storage device such as an HDD or SSD. Unlike RAM, the document remains saved after the computer is switched off.

### 3.9 Motherboard

The motherboard is the main circuit board that connects the major components of a computer.

It provides communication pathways between:

- CPU
- RAM
- Storage devices
- Graphics components
- Network interfaces
- Other connected hardware

### 3.10 GPU (Graphics Processing Unit)

The GPU processes graphics and performs parallel computations.

It is commonly used for:

- Displaying images and videos
- Gaming
- 3D rendering
- Video editing
- Machine learning workloads

A GPU may be integrated into the CPU or available as a separate graphics card.

### 3.11 NIC (Network Interface Card)

A Network Interface Card allows a computer to connect to a network.

Examples:

- Ethernet network adapter
- Wi-Fi adapter

It enables communication with other computers and network devices.

### 3.12 Input and Output Devices

**Input devices** provide data to the computer.

Examples:
- Keyboard
- Mouse
- Microphone
- Scanner
- Webcam

**Output devices** present processed information.

Examples:
- Monitor
- Printer
- Speakers
- Projector

Some devices, such as touchscreens, can perform both input and output functions.

### 3.13 Binary Number System

Computers represent and process digital information using binary values: 0 and 1.

A binary digit is called a bit.

| Unit | Meaning |
|---|---|
| Bit | A single binary digit (0 or 1) |
| Nibble | 4 bits |
| Byte | 8 bits |
| Kilobyte (KB) | Commonly 1,024 bytes in traditional memory measurements |
| Megabyte (MB) | 1,024 KB in traditional memory measurements |
| Gigabyte (GB) | 1,024 MB in traditional memory measurements |

**Example:**

The decimal number 5 is represented in binary as:

`101`

This is because:

`101 = (1 × 4) + (0 × 2) + (1 × 1) = 5`

Binary representation is an important foundation for computer architecture, memory addressing, networking and subnetting.

---

## 🧪 4. Practical Implementation

### 4.1 Environment and Requirements

| Requirement | Description |
|---|---|
| Operating System | Windows 11 |
| Command-line tool | Command Prompt (CMD) |
| System monitoring | Task Manager |
| File management | File Explorer |
| Documentation | Microsoft Word |
| Access | Normal user account for the listed inspection commands |

### 4.2 Open Command Prompt

**Steps:**

1. Press `Windows + R`.
2. Type `cmd`.
3. Press Enter.
4. Command Prompt opens.
5. Enter the commands given below one by one.

### 4.3 Identify the Computer Name

**Command:**

```cmd
hostname
```

**Purpose:**

Displays the name assigned to the computer.

**Why is it useful?**

Computer names help identify devices in a network and distinguish one machine from another.

### 4.4 Identify the Current User

**Command:**

```cmd
whoami
```

**Purpose:**

Displays the currently logged-in user account.

**Why is it useful?**

It helps identify the account under which commands and applications are running.

### 4.5 Check the Windows Version

**Command:**

```cmd
ver
```

**Purpose:**

Displays the Windows version information reported by the command interpreter.

**Why is it useful?**

It helps identify the Windows version family. For the complete Windows edition and OS build information, use Settings or System Information.

### 4.6 Display Detailed System Information

**Command:**

```cmd
systeminfo
```

**Purpose:**

Displays detailed information about the computer and operating system.

It can show information such as:

- Host name
- OS name
- OS version
- System manufacturer
- System model
- Processor
- BIOS information
- Installed physical memory
- Network configuration

**Why is it useful?**

It provides an overview of the computer's configuration without manually checking every system setting.

### 4.7 Inspect CPU Specifications

**Steps:**

1. Press `Ctrl + Shift + Esc`.
2. Open Task Manager.
3. Select the Performance tab.
4. Select CPU.

Observe:

- Processor name
- Utilization
- Speed
- Number of cores
- Number of logical processors
- CPU architecture, where displayed

**Why is it useful?**

It helps us understand the processor installed in the computer and observe its current activity.

### 4.8 Inspect RAM Specifications

**Steps:**

1. Open Task Manager.
2. Select Performance.
3. Select Memory.

Observe:

- Total installed memory
- Memory currently in use
- Available memory
- Memory speed, where displayed
- Number of memory slots used, where displayed

**Why is it useful?**

It helps us understand how much working memory is available and how much is currently being used.

### 4.9 Inspect Storage Information

**Steps:**

1. Open File Explorer.
2. Select This PC.
3. Right-click the C: drive.
4. Select Properties.
5. Observe the storage information.

Record:

- Total capacity
- Used space
- Free space

**Why is it useful?**

It helps us understand how much storage capacity is available for the operating system, applications and personal files.

### 4.10 Display Running Processes

**Command:**

```cmd
tasklist
```

**Purpose:**

Displays a list of currently running processes on the computer.

The output includes:

- Image Name
- PID (Process Identifier)
- Session Name
- Session Number
- Memory Usage

**What is a process?**

A process is a program that is currently executing.

For example, when we open a browser, the operating system creates and manages one or more processes associated with it.

**Why is it useful?**

It helps us observe running applications and understand how an operating system manages processes.

---

## 📖 5. CMD Commands — Quick Reference

| Command | Purpose |
|---|---|
| `hostname` | Displays computer name |
| `whoami` | Displays current user |
| `ver` | Displays Windows version information |
| `systeminfo` | Displays detailed system configuration |
| `tasklist` | Lists running processes |
| `dir` | Lists files and directories |
| `cd` | Changes the current directory |
| `mkdir` | Creates a directory |
| `cls` | Clears the CMD screen |
| `echo` | Displays text |
| `type filename.txt` | Displays text-file contents |
| `help` | Displays available CMD commands |

To understand any command in more detail, use:

```cmd
command /?
```

Example:

```cmd
tasklist /?
```

---

## 🔍 6. Observations and Analysis

During this practical, the following observations were made:

1. The computer has physical components such as a processor, memory and storage.
2. Windows provides built-in utilities to inspect system information.
3. CMD commands allow users to retrieve system details through a text-based interface.
4. Task Manager provides a graphical view of CPU and memory usage.
5. Running programs are represented by processes managed by the operating system.
6. Computer memory and secondary storage serve different purposes.
7. Binary representation forms the foundation of digital computing.

**My system specifications:**

Fill in these values using your actual computer:

| Specification | Observed Value |
|---|---|
| Computer Name | [Enter your result] |
| Windows Version | [Enter your result] |
| Processor | [Enter your result] |
| CPU Cores | [Enter your result] |
| Logical Processors | [Enter your result] |
| Installed RAM | [Enter your result] |
| Storage Capacity | [Enter your result] |
| Available Storage | [Enter your result] |

Do not publish sensitive information such as product IDs, serial numbers, private network details or personal account information.

---

## 🧠 7. Important Learnings

After completing this practical, we should understand:

- A computer accepts input, processes data, stores information and produces output.
- Hardware represents the physical components of a computer.
- Software provides the instructions that tell hardware what to do.
- The CPU executes instructions and performs calculations.
- RAM temporarily stores actively used data.
- ROM and firmware storage retain essential instructions.
- Cache improves access to frequently used information.
- HDDs and SSDs provide long-term storage.
- The motherboard connects the major hardware components.
- Binary uses 0 and 1 to represent digital information.
- Windows CMD provides a command-line interface to interact with the operating system.
- Processes are running instances of programs.

---

## 📝 8. Knowledge Check

Try answering these questions without referring to the theory section.

1. What are the four major operations performed by a computer?
2. What is the difference between hardware and software?
3. Why is the CPU called the brain of the computer?
4. What are the functions of ALU and CU?
5. What is the difference between RAM and ROM?
6. Why is cache memory important?
7. What is the difference between HDD and SSD?
8. What is the purpose of a motherboard?
9. What is a bit?
10. Why do computers use binary?
11. Which CMD command displays the computer name?
12. Which command displays detailed system information?
13. What is a process?
14. Which CMD command lists currently running processes?
15. What is the difference between primary memory and secondary storage?

---

## 💡 9. Practice Tasks

Try these additional exercises to strengthen your understanding.

| Task | Command / Activity |
|---|---|
| Display your computer name | `hostname` |
| Display your user account | `whoami` |
| Display Windows version | `ver` |
| Inspect full system details | `systeminfo` |
| List running processes | `tasklist` |
| Explore CMD help | `help` |
| Explore tasklist options | `tasklist /?` |
| Open Task Manager | `Ctrl + Shift + Esc` |
| Inspect CPU and RAM | Task Manager → Performance |
| Inspect disk capacity | File Explorer → This PC |

**Challenge:**

Can you explain what happens inside the computer when you open a web browser?

Try connecting these concepts:

- Input
- CPU
- RAM
- Storage
- Operating System
- Process
- Output

Write your explanation in your own words.

---

## 🔗 10. Learn More — External Resources

The following resources can help you explore these concepts in greater depth.

### Computer Fundamentals

- [Computer Science — Harvard CS50](https://cs50.harvard.edu/x/) — Introductory computer science course.
- [OpenStax — Introduction to Computer Science](https://openstax.org/subjects/computer-science) — Free educational materials.
- [Computer Organization — Nand2Tetris](https://www.nand2tetris.org/) — Understand how computers work from basic logic gates to computer systems.

### Windows and CMD

- [Microsoft Learn — Windows Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands) — Official Windows command reference.
- [Microsoft Learn — systeminfo](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/systeminfo) — Detailed system information command.
- [Microsoft Learn — tasklist](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tasklist) — Understand running processes.
- [Microsoft Support — System Information](https://support.microsoft.com/en-us/windows/experience/description-of-microsoft-system-information-msinfo32-exe-tool) — Explore hardware and software information.
- [Microsoft Support — System Configuration Tools](https://support.microsoft.com/en-us/windows/experience/system-configuration-tools-in-windows) — Learn about Windows system utilities.

### Further Learning

- [Computer Architecture — MIT OpenCourseWare](https://ocw.mit.edu/) — University-level computer science courses.
- [Khan Academy — Computing](https://www.khanacademy.org/computing) — Beginner-friendly computing lessons.

---

## 📸 11. Practical Evidence

Screenshots of the practical execution and system inspection are included in the accompanying Word document.

**Evidence document:**

`practical-01-computer-basics.docx`

The Word document contains screenshots demonstrating:

1. CMD system identification.
2. Detailed system information.
3. CPU specifications.
4. RAM specifications.
5. Storage details.
6. Running processes.

The screenshots represent actual observations from the practical environment.

---

## ✅ 12. Result

The fundamentals of computer hardware, software, memory, processing and storage were studied.

Windows CMD commands were executed to inspect computer and operating system information. Task Manager and File Explorer were used to examine CPU, RAM and storage specifications.

The practical helped establish a foundation for further learning in Operating Systems, Linux, Computer Networks, DBMS, Routing and Computer Architecture.

---

## 🚀 13. Connection to Future Modules

This practical provides the foundation for the upcoming subjects:

| Future Subject | Connection |
|---|---|
| Operating Systems | CPU, RAM, processes and resource management |
| Linux | Command-line interaction and system administration |
| Computer Networks | Network Interface Cards and digital communication |
| Routing | Binary numbers and IP addressing |
| Subnetting | Binary conversion and network address calculations |
| DBMS | Data storage and information management |
| Data Structures | Organising and processing information |
| Algorithms | Step-by-step problem solving |

---

<p align="center">
  <b>Learning one concept at a time. Building strong computer science fundamentals. 🚀</b>
</p>
