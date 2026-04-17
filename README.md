# AeroLogic Airline Reservation System ✈️

> **Course:** TDS6213 Data Structures and Algorithms
> **Institution:** Multimedia University (MMU)

A sophisticated C++ console-based airline reservation system implementing core data structures and algorithms, including 2D Arrays, Linked Lists, Bubble Sort, and Linear Search.

## 🚀 Features

The system provides full CRUD (Create, Read, Update, Delete) operations with an intuitive visual console interface.

- **Seat Booking & Management:** Book, cancel, and modify passenger seat reservations.
- **Visual Seat Map:** Real-time visual display of available and occupied seats.
- **Passenger Search System:** Find registered passengers efficiently.
- **Flight Statistics:** View occupancy rates, revenue statistics, and available capacity.
- **Boarding Passes:** Generate and print stylish passenger boarding passes.
- **Undo Operation:** Includes a quick undo mechanism for the last booking.

## 🗂️ Project Structure

```bash
TDS6213-DATA-STRUCTURES-AND-ALGORITHMS/
├── bin/          # Compiled executable binaries
├── media/        # Screenshots and system preview images
└── src/          # Source code files
    ├── aerologic.cpp   # Main entry point and game loop
    ├── FlightSystem    # Core flight management logic
    ├── Passenger       # Passenger data models
    ├── DataStructures  # Implementations of DS (arrays, etc.)
    └── Utility         # Helper functions (color, clear screen, etc.)
```

## 🔐 System Access

The system implements Role-Based Access Control (RBAC) with predefined default credentials:

| Role | Username | Password | Access Level |
|------|----------|----------|--------------|
| **Admin** | `admin` | `mmu123` | Full System Management & Reporting |
| **Passenger** | `user` | `123` | Basic Booking & Viewing |

## 🛠️ How to Compile & Run

### Prerequisites
- A C++ Compiler (e.g., GCC, Clang, or MSVC)
- Support for C++11 or higher.

### Compilation
Navigate to the `src` folder and compile using `g++` (or your preferred compiler):
```bash
cd src
g++ aerologic.cpp FlightSystem.cpp Utility.cpp -o ../bin/aerologic
```

### Execution
```bash
# On Windows
cd ../bin
start aerologic.exe

# On Linux/macOS
cd ../bin
./aerologic
```

## 📸 System Previews

Here are some screenshots demonstrating the system interface:

<p align="center">
  <img src="media/flight_sys1.png" width="45%" alt="Flight System Interface 1" />
  <img src="media/flight_sys2.png" width="45%" alt="Flight System Interface 2" />
</p>
<p align="center">
  <img src="media/flight_sys3.png" width="45%" alt="Flight System Interface 3" />
  <img src="media/flight_sys4.png" width="45%" alt="Flight System Interface 4" />
</p>

---
*Built for TDS6213 - Engineering robust data management systems.*
