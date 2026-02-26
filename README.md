# Hotel Management System (C++)

## 📌 Project Overview
This is a console-based **Hotel Management System (HMS)** built in C++.  
It streamlines hotel operations by allowing customers to book, cancel, or check rooms, while giving admins control over floors, room management, and booking requests.  
The system demonstrates efficient use of **object-oriented design** and data structures to model real-world hotel operations.

## 🛠 Skills & Concepts Demonstrated
- **Object-Oriented Programming (OOP):** Classes, objects, and encapsulation  
- **Data Structures:** Stack (for booking history) and Queue (for pending requests)  
- **System Design:** Modular design separating responsibilities across classes (Hotel, Floor, Room, Booking)  
- **Dynamic Memory Management:** Using destructors for resource cleanup  
- **Workflow Implementation:** Managing customer and admin interactions, room availability, and booking priorities  
- **File Handling (optional):** Can be extended to store logs or reports

## 🎯 What I Learned / Achievements
- Designing and implementing a multi-class system with clear responsibilities  
- Handling real-world scenarios like booking priorities and availability checks  
- Implementing both **LIFO (stack)** and **FIFO (queue)** mechanisms in practice  
- Building a complete workflow for both customer and admin operations  
- Strengthened **C++ programming**, problem-solving, and system design skills

## ▶ How to Compile & Run
Compile all source files using:

```bash
g++ main.cpp Booking_req.cpp Floor.cpp Hotel.cpp Room.cpp queue.cpp stack.cpp start.cpp -o hotel
./hotel.exe   # Windows
# or
./hotel       # Linux/Mac

Hotel-Management-System/
├── main.cpp
├── Booking_req.cpp
├── Floor.cpp
├── Hotel.cpp
├── Room.cpp
├── queue.cpp
├── stack.cpp
├── start.cpp
├── Report.pdf
└── README.md


