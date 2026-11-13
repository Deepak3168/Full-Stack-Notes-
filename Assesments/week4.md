# Python OOP Assessment
## Project: Parking Lot Management System

**Difficulty:** Beginner – Intermediate  
**Technology:** Python  
**Application Type:** Console-based application  
**Time Limit:** 2–3 Sessions  
**Storage:** In-memory (Python lists and objects)  

---

## 1. Problem Statement

Develop a **Parking Lot Management System** using Python Object-Oriented Programming.

The application should allow a parking lot administrator to manage parking slots, register vehicles, park vehicles, release vehicles, and calculate parking fees.

The system should support different vehicle types, such as Cars and Bikes, with different parking rates.

Your application must demonstrate how OOP concepts can be applied to solve a real-world problem.

## 2. Functional Requirements

Your application must support the following operations:

1. Register a vehicle.
2. Display all available parking slots.
3. Park a vehicle in an available slot.
4. Remove a vehicle from a parking slot.
5. Display all currently parked vehicles.
6. Calculate parking charges.
7. Generate a parking receipt.
8. Display parking history.

## 3. OOP Requirements

Your implementation must demonstrate the following concepts:

| OOP Concept | Expected Implementation |
|---|---|
| Encapsulation | Protect vehicle registration details and parking slot status. |
| Inheritance | Create Car and Bike classes inheriting from Vehicle. |
| Abstraction | Define Vehicle as an abstract base class. |
| Polymorphism | Implement different parking fee calculations for different vehicle types. |
| Composition | ParkingLot manages its parking slots. |
| Aggregation | ParkingLot can manage independently created vehicle objects. |
| Association | ParkingTicket connects a vehicle with its parking slot. |

## 4. Suggested Class Responsibilities

You are responsible for designing the classes and their relationships.

### A. Vehicle (Abstract Class)

Attributes:
- Registration number
- Owner name

Methods:
- Display vehicle details.
- Calculate parking fee (abstract method).

### B. Car

Inherits from Vehicle.

Additional attributes:
- Parking rate per hour.

Methods:
- Implement parking fee calculation.

### C. Bike

Inherits from Vehicle.

Additional attributes:
- Parking rate per hour.

Methods:
- Implement parking fee calculation.

### D. ParkingSlot

Attributes:
- Slot number
- Availability status
- Currently parked vehicle

Methods:
- Park a vehicle.
- Remove a vehicle.
- Check slot availability.

### E. ParkingTicket

Attributes:
- Ticket ID
- Vehicle
- Parking slot
- Entry time
- Exit time

Methods:
- Calculate parking duration.
- Calculate total parking charges.
- Generate parking receipt.

### F. ParkingLot

Attributes:
- Parking slots
- Parking records

Methods:
- Register or manage parking slots.
- Park a vehicle.
- Release a vehicle.
- Display available slots.
- Display parked vehicles.
- Display parking history.

## 5. Application Menu

Your application should provide the following menu:

```text
===================================
       PARKING LOT MANAGEMENT
===================================

1. Register Vehicle
2. Display Available Slots
3. Park Vehicle
4. Remove Vehicle
5. Display Parked Vehicles
6. View Parking History
7. Generate Parking Receipt
8. Exit

===================================
Enter your choice:
```

## 6. Business Rules

Follow these rules while implementing the application:

1. A vehicle cannot occupy more than one parking slot at a time.
2. A vehicle cannot be parked if all slots are occupied.
3. An occupied slot cannot accept another vehicle.
4. A vehicle must be parked before it can be removed.
5. Each vehicle must have a unique registration number.
6. Cars and bikes must have different parking rates.
7. Parking charges must depend on the duration of parking.
8. Once a vehicle leaves, its parking slot must become available.
9. Parking history must preserve completed parking records.
10. Invalid inputs must be handled appropriately.

**Assumption:** For this assessment, use a simplified parking fee calculation based on hourly rates. You may round partial hours up to the next full hour.

## 7. Sample Application Output

### Available Slots

```text
========== AVAILABLE SLOTS ==========

Slot 1 : Available
Slot 2 : Occupied
Slot 3 : Available
Slot 4 : Occupied
Slot 5 : Available
```

### Parking Confirmation

```text
========== PARKING CONFIRMATION ==========

Vehicle       : AP05AB1234
Vehicle Type  : Car
Owner         : Rahul
Parking Slot  : 2
Entry Time    : 10:30 AM

Vehicle parked successfully!
```

### Parking Receipt

```text
============= PARKING RECEIPT =============

Ticket ID         : 1001
Registration No   : AP05AB1234
Vehicle Type      : Car
Parking Slot      : 2

Entry Time        : 10:30 AM
Exit Time         : 01:30 PM
Duration          : 3 Hours

Parking Rate      : Rs. 30 / Hour
Total Amount      : Rs. 90

============================================
          THANK YOU!
============================================
```

*The values above are illustrative.*

## 8. Bonus Challenges

Complete these tasks after implementing all the basic requirements:

- Add different parking rates for different vehicle types.
- Prevent duplicate vehicle registration.
- Display total parking revenue.
- Display the number of occupied and available slots.
- Search for a vehicle using its registration number.
- Generate a unique parking ticket ID.
- Display the highest-paying vehicle in parking history.
- Add a third vehicle type, such as Truck.

## 9. Assessment Evaluation

| Evaluation Criteria | Marks |
|---|---:|
| Class and object design | 10 |
| Encapsulation | 10 |
| Inheritance | 10 |
| Abstraction | 10 |
| Polymorphism | 10 |
| Composition and aggregation | 10 |
| Application functionality | 20 |
| Business rules and validations | 10 |
| Code readability and organization | 10 |
| **Total** | **100** |

## 10. Submission Guidelines

1. Submit the complete Python source code.
2. Use separate classes for different responsibilities.
3. Follow proper naming conventions.
4. Avoid unnecessary code duplication.
5. Handle invalid user inputs.
6. Demonstrate all required OOP concepts.
7. Test the application with multiple vehicles.

**Important:** Do not simply create classes to demonstrate OOP concepts. Design the application so that each class has a meaningful responsibility and the objects interact naturally.

---

### Final Objective

Build a working Parking Lot Management System that demonstrates your ability to translate real-world requirements into a well-structured object-oriented Python application.
