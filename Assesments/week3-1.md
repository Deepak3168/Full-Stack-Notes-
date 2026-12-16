# **Mini Project: Library Management System**


## **Persistent storage**

```
library.json
```

## **Features**

```
1. Add Book
2. View All Books
3. Search Book
4. Update Book
5. Delete Book
6. Register Member
7. View Members
8. Borrow Book
9. Return Book
10. Library Summary
11. Exit
```

## **Data Models**

**Book Information**

Each book should contain:

- ID
- Title
- Author
- Category
- Price
- Total Copies
- Available Copies

**Member Information**

Each member should contain:

- Member ID
- Name
- Email
- Phone Number
- Borrowed Books (list of book IDs)

## **Add Book**

Add a new book to the library.

Example:

```
Title: Python Crash Course
Author: Eric Matthes
Category: Programming
Price: 650
Total Copies: 5
```

## **View Books**

Display all available books.

```
ID   Title                  Author          Available
1    Python Crash Course   Eric Matthes    5
2    Clean Code             Robert Martin   3
3    Atomic Habits          James Clear     0
```

## **Search Book**

Allow users to search by:

- Book ID
- Title
- Author
- Category

Example:

```
Enter search keyword: Python

Search Results:

1. Python Crash Course
   Author: Eric Matthes
   Available Copies: 5
```

## **Register Member**

Register a new library member.

```
Name: Deepak
Email: deepak@example.com
Phone: 9876543210

Member registered successfully.
Member ID: 101
```

## **Borrow Book**

A registered member can borrow an available book.

```
Enter Member ID: 101
Enter Book ID: 1

Book borrowed successfully.

Available Copies: 4
```

Rules:

- Member must exist.
- Book must exist.
- At least one copy must be available.
- A member cannot borrow the same book twice.

## **Return Book**

Allow members to return borrowed books.

```
Enter Member ID: 101
Enter Book ID: 1

Book returned successfully.

Available Copies: 5
```

Do not allow returning a book that the member hasn't borrowed.

## **Library Summary**

Display:

```
Total Books: 3
Total Book Copies: 8
Available Copies: 7
Borrowed Copies: 1
Total Members: 10
```

## **Suggested Structure**

```
library-management/
│
├── main.py
├── books.py
├── members.py
├── transactions.py
├── file_manager.py
│
└── library.json
```

## **Requirements**

Students must use:

- Functions
- Modules
- Lists and dictionaries
- Loops
- Conditions
- Exception handling
- File handling
- JSON
- List comprehensions
- Functions with arguments and return values

## **Persistence**

The application should:

1. Load library data from `library.json` when starting.
2. Save changes whenever books or members are added, updated, or deleted.
3. Save borrowing and returning transactions.
4. Preserve all information after restarting the application.

## **Evaluation Focus**

Evaluate the student's ability to:

- Design dictionaries and nested data structures.
- Implement CRUD operations.
- Establish relationships between members and books using IDs.
- Write reusable functions.
- Implement search and filtering.
- Handle invalid IDs and unavailable books.
- Prevent inconsistent stock quantities.
- Use comprehensions appropriately.
- Separate responsibilities across modules.
- Maintain data consistency when borrowing and returning books.

## **Restrictions**

- No AI models.
- No ChatGPT/Copilot.
- No coding agents.
- No external databases.
- No hard-coded operation results.
- Use JSON for persistent storage.

## **Submission**

Create a GitHub repository named:

```
fullstack-gwt-week3
```

Push the completed project to the `main` branch.

## **Expected Outcome**

The application should allow users to manage a library through a CLI, including books, members, borrowing, and returning.
