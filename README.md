# Railway Reservation System (C)

A **console-based Railway Reservation System** developed in **C**.  
This application simulates real-world railway booking operations using efficient data structures like **Binary Search Trees** and **Linked Lists**.

## Project Overview

The Railway Reservation System provides a menu-driven interface that allows users to:

- View available trains
- Book tickets
- View passenger bookings
- Cancel tickets
- Exit the system safely

The project focuses on applying **core data structures and C programming concepts** to solve a real-life problem.

## Key Concepts Used

- **C Programming**
- **Structures (`struct`)**
- **Dynamic Memory Allocation (`malloc`, `free`)**
- **Binary Search Tree (BST)** – for storing and searching train details
- **Singly Linked List** – for managing passenger bookings
- **Time Handling (`time.h`)**
- **Menu-driven CLI application**

##  Features

###  View Trains
- Displays all available trains
- Shows train number, name, source, destination, seats left, departure & arrival time
- Trains are displayed in sorted order using BST traversal

###  Book Ticket
- Book tickets by entering train name
- Checks seat availability
- Generates a unique ticket number
- Stores booking date and time automatically

###  View Bookings
- Displays all passengers booked for a selected train
- Shows passenger details in tabular format

###  Cancel Ticket
- Cancel a ticket using ticket number
- Updates seat availability dynamically


##  Data Structures Used

| Data Structure | Purpose |
|---------------|--------|
| Binary Search Tree | Store and search train details efficiently |
| Singly Linked List | Manage dynamic passenger bookings |


##  How to Compile and Run

### Requirements
- GCC Compiler
- Any OS that supports C (Windows / Linux / macOS)

### Steps

```bash
gcc railway_reservation.c -o railway
./railway
