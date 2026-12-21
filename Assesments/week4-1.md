
# **Project 1: Hospital Appointment & Patient Care Management System**

## **Problem Statement**

Design and implement a hospital management system that allows hospitals to manage patients, doctors, appointments, prescriptions, and payments.

The system should support appointment scheduling, patient care management, consultation payments, and prescription generation.

## **Functional Requirements**

### **1. People Management**

- Support different types of people associated with the hospital.
- Manage patient and doctor information.
- Maintain patient medical history.
- Manage doctor specializations and consultation fees.

### **2. Hospital Management**

- Register and manage doctors and patients.
- Allow doctors and patients to be associated with multiple hospital operations.
- Support adding and removing doctors and patients.
- Ensure that removing an association does not destroy the associated object.

### **3. Appointment Management**

- Schedule appointments between patients and doctors.
- Maintain appointment dates, times, and statuses.
- Prevent multiple appointments for the same doctor at the same time.
- Support appointment cancellation and completion.
- Prevent invalid appointment status transitions.

### **4. Prescription Management**

- Generate prescriptions for completed appointments.
- Support multiple medicines in a prescription.
- Maintain dosage, duration, and instructions.
- Prevent prescriptions from being generated for cancelled appointments.

### **5. Payment Management**

- Support multiple payment methods.
- Calculate consultation fees.
- Process payments according to the selected payment method.
- Maintain payment status.

## **Testing Requirements**

Write unit tests using `pytest` to verify:

1. Successful patient and doctor registration.
2. Appointment scheduling.
3. Prevention of conflicting appointments.
4. Appointment cancellation.
5. Invalid appointment status transitions.
6. Prescription generation.
7. Prevention of prescriptions for cancelled appointments.
8. Multiple medicines in a prescription.
9. Payment processing through different payment methods.
10. Invalid input handling.
11. Object lifecycle management.
12. Correct implementation of composition and aggregation.

## **Expected Demonstration**

Demonstrate a complete workflow:

1. Register a hospital.
2. Register doctors and patients.
3. Schedule an appointment.
4. Complete the appointment.
5. Generate a prescription.
6. Process the consultation payment.
7. Remove a doctor from the hospital.
8. Verify that independently existing objects remain valid.

# **Project 2: Online Learning & Examination Management System**

## **Problem Statement**

Design and implement an online learning platform where instructors can create courses, students can enroll in courses, and students can participate in examinations.

The system should support course management, learning content organization, student enrollment, examinations, answer submissions, evaluation, and result generation.

## **Functional Requirements**

### **1. User Management**

- Support different types of users.
- Manage student and instructor information.
- Allow instructors to manage their courses.
- Allow students to participate in learning activities.

### **2. Course Management**

- Create and manage courses.
- Associate instructors with courses.
- Support adding and removing courses.
- Allow courses to exist independently of their instructor's collection.

### **3. Course Content Management**

- Organize courses into multiple modules.
- Organize modules into multiple lessons.
- Maintain lesson information and learning content.
- Support adding and removing course content.

### **4. Student Enrollment**

- Allow students to enroll in multiple courses.
- Prevent duplicate enrollments.
- Support enrollment cancellation.
- Maintain enrollment information.
- Ensure that unenrolling a student does not destroy the student or course.

### **5. Examination Management**

- Create examinations for courses.
- Support different question types:
  - Multiple-choice questions.
  - True/false questions.
  - Descriptive questions.
- Allow students to submit answers.
- Prevent submissions after an examination is closed.

### **6. Evaluation and Results**

- Evaluate different question types according to their evaluation rules.
- Automatically evaluate objective questions.
- Support manual evaluation of descriptive questions.
- Calculate total marks and percentages.
- Generate examination results.
- Prevent invalid marks from being awarded.

### **7. Notification Management**

- Support different notification methods.
- Send notifications to students regarding course updates and examination activities.
- Ensure that different notification methods follow a common interface.

## **Testing Requirements**

Write unit tests using `pytest` to verify:

1. Student and instructor registration.
2. Course creation and management.
3. Course content organization.
4. Adding modules and lessons.
5. Student enrollment.
6. Prevention of duplicate enrollment.
7. Student unenrollment.
8. Examination creation.
9. Support for different question types.
10. Answer submission.
11. Automatic evaluation.
12. Manual evaluation.
13. Examination result calculation.
14. Prevention of submissions after examination closure.
15. Notification delivery through different methods.
16. Object lifecycle management.
17. Correct implementation of composition and aggregation.

## **Expected Demonstration**

Demonstrate a complete workflow:

1. Register an instructor and multiple students.
2. Create a course.
3. Organize the course into modules and lessons.
4. Enroll students in the course.
5. Create an examination.
6. Add different types of questions.
7. Allow students to submit answers.
8. Evaluate student submissions.
9. Generate examination results.
10. Unenroll a student and verify that independently existing objects remain valid.

# **Final Submission Requirements**

For each project, submit:

- Python source code.
- Properly organized project structure.
- Implementation of all four OOP pillars.
- Demonstration of composition.
- Demonstration of aggregation.
- Input validation and exception handling.
- Unit tests using `pytest`.
- Tests for both successful and unsuccessful scenarios.
- A `main.py` demonstrating the complete workflow.
- A `README.md` containing project setup and execution instructions.

**Important:** Your implementation must demonstrate actual object relationships and their lifecycle behavior. Simply creating classes or mentioning composition and aggregation is not sufficient.
