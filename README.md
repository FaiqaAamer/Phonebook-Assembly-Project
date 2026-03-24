# 📖 Assembly Language Phonebook Management System

## 🚀 Introduction
This project was developed during my 3rd semester of Computer Science as a semester project under the guidance of **Ms. Mufrah**.  
It is a **Phonebook Management System** implemented in **x86 Assembly Language**, focusing on low‑level programming concepts such as registers, memory organization, arrays, and DOS interrupts.

Unlike modern applications built with high‑level languages and graphical interfaces, this project demonstrates how software interacts directly with hardware and memory.

---

## 📌 Project Highlights
• Written entirely in x86 Assembly Language  
• Console‑based, menu‑driven interface  
• Modular procedures for clarity and reusability  
• Emphasis on memory management and array handling  
• Utilized DOS interrupts for input/output operations  

---

## ⚙️ Core Functionalities
• Add Contact  
• Update Contact  
• Search Contact  
• Delete Contact  
• Display All Contacts  
• Exit Program  

---

## 💡 My Contribution
I primarily worked on the **Add Contact function**, which involved:  
• Capturing user input for name and number  
• Storing data efficiently in arrays  
• Ensuring proper formatting and validation  

This strengthened my skills in **string handling, array management, and interrupt‑driven I/O**.

---

## 📖 Key Learnings
• Low‑level program execution and debugging  
• Efficient data storage using arrays  
• Procedure‑based modular programming  
• Collaborating on system‑level projects  

---

## 🛠️ How to Run
1. Install **DOSBox** or any 8086 emulator.  
2. Assemble the source code using **MASM/TASM**.  
3. Run the program in the DOS environment.  

Example:
```bash
tasm phonebook.asm
tlink phonebook.obj
phonebook.exe
