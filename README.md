# 📚 Library Management System

A comprehensive Java-based library management application that handles book cataloging, borrowing, returning, and search functionality with robust exception handling and data validation.

## 🎯 Overview

LibraryManagementSystem is a professional-grade library management solution designed to handle library operations efficiently. It provides functionality for managing a library catalog, processing book loans, tracking returns, and searching for books. The system implements custom exception handling for robust error management and data integrity validation.

## ✨ Features

- **Library Catalog Management**
  - Add books to the library catalog
  - Store comprehensive book information (ISBN, title, author)
  - Prevent duplicate book entries
  - ISBN validation (numeric characters only)
  - Update and delete book records

- **Loan Management**
  - Create book loans with borrower information
  - Track due dates for borrowed books
  - Prevent loans for non-existent books
  - Validate loan dates (must be future dates)
  - Track loan status and return information

- **Book Returns**
  - Process book returns
  - Update loan status as returned
  - Validate returned book existence
  - Track return dates

- **Search Functionality**
  - Search books by title keywords
  - Case-insensitive search
  - Display matching book results
  - Author information retrieval

- **Data Persistence**
  - Library catalog stored in file format
  - Easy data import/export
  - Structured data representation

- **Exception Handling**
  - Custom exceptions for specific error cases
  - `InvalidBookException`: Invalid book data
  - `NoSuchBookException`: Book not found
  - `InvalidLoanException`: Invalid loan parameters
  - Graceful error reporting

## 🛠️ Tech Stack

- **Language:** Java
- **Architecture:** Object-Oriented Design
- **Data Storage:** File-based (libraryCatalog.txt)
- **Exception Handling:** Custom Exceptions

## 📋 Requirements

- Java Runtime Environment (JRE) 8 or higher
- Java Development Kit (JDK) for building from source
- Text editor or IDE for viewing/editing catalog files

## ⚙️ Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/cago8/LibraryManagementSystem.git
   cd LibraryManagementSystem
   ```

2. **Compile the project:**
   ```bash
   javac -d bin src/**/*.java
   ```

3. **Run the application:**
   ```bash
   java -cp bin Main
   ```

## 🚀 Getting Started

### Step 1: Initialize the Library

1. Launch the application
2. The system initializes the library catalog

### Step 2: Add Books to Catalog

Books can be added using the input format:
```
ISBN Title Author
1234567890123 Java Programming John Smith
2345678901234 Python Programming Jane Doe
3456789012345 Ruby Programming Lucy Adams
```

**ISBN Requirements:**
- Must be exactly 13 characters
- Must contain only numeric characters
- Unique per book
- No duplicates allowed

### Step 3: Create Book Loans

Create a loan for a borrower:
```
Loan created: Borrower: Fatma, Book: Java Programming, Due date: 2023-06-05
```

**Loan Requirements:**
- Book must exist in catalog
- Borrower name required
- Due date must be in the future
- ISBN must be valid and numeric

### Step 4: Return Books

Process book returns:
```
Book returned: Java Programming, ISBN: 1234567890123
```

**Return Requirements:**
- Book must exist in catalog
- Book must be currently on loan

### Step 5: Search Library

Search for books by keyword:
```
Matching books with 'Programming':
Book: Java Programming, ISBN: 1234567890123, Author: John Smith
Book: Python Programming, ISBN: 2345678901234, Author: Jane Doe
```

## 📊 Sample Output

### Input File Format
```
1234567890123 Java Programming John Smith
2345678901234 Python Programming Jane Doe
123456789012X JavaScript Programming William Brown
3456789012345 Ruby Programming Lucy Adams
5678901234567 Reinforcement Learning Richard Sutton
```

### Output
```
Book added: Java Programming, ISBN: 1234567890123, Author: John Smith
Book added: Python Programming, ISBN: 2345678901234, Author: Jane Doe
InvalidBookException: Book is invalid because the ISBN should contain only numeric characters
Book added: Ruby Programming, ISBN: 3456789012345, Author: Lucy Adams
Book added: Reinforcement Learning, ISBN: 5678901234567, Author: Richard Sutton

Loan created: Borrower: Fatma, Book: Java Programming, Due date: 2023-06-05
Loan created: Borrower: Vahideh, Book: Python Programming, Due date: 2023-06-10
NoSuchBookException: Loan aborted because the book with ISBN 123456789012X does not exist in the MyLibrary library
NoSuchBookException: Loan aborted because the book with ISBN 1111111111111 does not exist in the MyLibrary library
InvalidLoanException: Loan is invalid because the due date should be a future date

Book returned: Java Programming, ISBN: 1234567890123
Book returned: Python Programming, ISBN: 2345678901234
NoSuchBookException: Loan aborted because the book with ISBN 1111111111111 does not exist in the MyLibrary library

All loans:
Loan 1: Borrower: Fatma, Book: Java Programming, Due date: 2023-06-05, Returned: true
Loan 2: Borrower: Vahideh, Book: Python Programming, Due date: 2023-06-10, Returned: true

Matching books with 'Programming':
Book: Java Programming, ISBN: 1234567890123, Author: John Smith
Book: Python Programming, ISBN: 2345678901234, Author: Jane Doe
Book: Ruby Programming, ISBN: 3456789012345, Author: Lucy Adams
```

## 📁 Project Structure

```
LibraryManagementSystem/
├── src/
│   ├── Main.java                      # Application entry point
│   ├── Library.java                   # Library management class
│   ├── Book.java                      # Book representation
│   ├── Loan.java                      # Loan management
│   ├── InvalidBookException.java      # Custom exception
│   ├── NoSuchBookException.java       # Custom exception
│   ├── InvalidLoanException.java      # Custom exception
│   └── [other supporting classes]
├── bin/                               # Compiled class files
├── libraryCatalog.txt                # Book catalog data
└── README.md
```

## 🏗️ Core Components

### Book Class
Represents a single book in the library.

```java
class Book {
    String isbn;              // 13-digit numeric identifier
    String title;             // Book title
    String author;            // Author name
}
```

**Validation:**
- ISBN must be exactly 13 characters
- ISBN must contain only numeric characters
- No duplicate ISBNs allowed

### Loan Class
Represents a book loan transaction.

```java
class Loan {
    String borrowerName;      // Name of borrower
    Book book;                // Book being loaned
    LocalDate dueDate;        // When book is due
    boolean returned;         // Return status
}
```

**Validation:**
- Due date must be in the future
- Book must exist in library
- Loan must be unique per borrower-book-duedate combination

### Library Class
Main library management system.

```java
class Library {
    List<Book> books;         // Catalog of books
    List<Loan> loans;         // List of loans
    
    // Operations
    addBook()                 // Add book to catalog
    addLoan()                 // Create loan
    returnBook()              // Process return
    searchBooks()             // Search by title
    getBook()                 // Retrieve specific book
    getAllLoans()             // List all loans
}
```

### Custom Exceptions

1. **InvalidBookException**
   - Thrown when book data is invalid
   - Reasons: invalid ISBN format, missing fields

2. **NoSuchBookException**
   - Thrown when requested book doesn't exist
   - Occurs during loan or return operations

3. **InvalidLoanException**
   - Thrown when loan parameters are invalid
   - Reasons: past due date, duplicate loan

## 💡 How It Works

### Add Book Process
```
Input: "1234567890123 Java Programming John Smith"
         ↓
Validation: ISBN format, uniqueness
         ↓
If valid: Add to catalog
If invalid: Throw InvalidBookException
         ↓
Output: "Book added: Java Programming..."
```

### Create Loan Process
```
Input: Borrower, Book ISBN, Due Date
         ↓
Validation: ISBN exists, date is future
         ↓
If valid: Create loan record
If invalid: Throw appropriate exception
         ↓
Output: "Loan created: Borrower: X, Book: Y..."
```

### Return Book Process
```
Input: Book ISBN
         ↓
Validation: Book exists, has active loan
         ↓
If valid: Mark as returned
If invalid: Throw exception
         ↓
Output: "Book returned: X, ISBN: Y"
```

### Search Process
```
Input: Search keyword
         ↓
Iterate through books
         ↓
Case-insensitive title match
         ↓
Display matching books with details
```

## 🔧 Data Format

### libraryCatalog.txt Format
```
ISBN Title Author
1234567890123 Java Programming John Smith
2345678901234 Python Programming Jane Doe
```

**Format Requirements:**
- One book per line
- Space-separated values
- ISBN (13 digits), Title, Author
- No special characters in ISBN

## 🧪 Test Scenarios

The application demonstrates:

1. **Book Addition**
   - Valid book addition
   - Invalid ISBN (non-numeric)
   - Duplicate ISBN prevention

2. **Loan Creation**
   - Successful loan for existing book
   - Loan for non-existent book
   - Loan with past due date

3. **Book Returns**
   - Successful return
   - Return of non-existent book

4. **Search**
   - Keyword matching
   - Multiple matching results
   - No matches

## 📊 Validation Rules

| Component | Rule | Error Type |
|-----------|------|-----------|
| ISBN | 13 characters, numeric only | InvalidBookException |
| ISBN | Must be unique | InvalidBookException |
| Loan Date | Must be future date | InvalidLoanException |
| Loan Book | Must exist in catalog | NoSuchBookException |
| Return Book | Must exist in catalog | NoSuchBookException |

## 🔐 Data Integrity

- Duplicate ISBN prevention
- ISBN format validation
- Future date enforcement for loans
- Book existence verification
- Return status tracking

## 🎯 Use Cases

### Academic Library
- Manage textbook collection
- Track student borrowing
- Enforce return deadlines

### Public Library
- Large book catalog
- Multiple borrower support
- Overdue tracking

### Special Library
- Specialized collection management
- Research material tracking
- Professional resource library

## 🤝 Contributing

We welcome contributions! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/EnhancedSearch`)
3. Commit your changes (`git commit -m 'Add feature'`)
4. Push to the branch (`git push origin feature/EnhancedSearch`)
5. Open a Pull Request

### Enhancement Ideas
- GUI interface with JavaFX/Swing
- Database persistence (SQL)
- Email notifications for overdue books
- Book reservations
- Fine calculation for late returns
- Barcode scanning support
- Multi-library system
- Advanced search filters
- Member management
- Statistics and reporting

## 📧 Contact

For questions or feedback:
- **Email:** [cagribilginer60@gmail.com](mailto:cagribilginer60@gmail.com)
- **GitHub:** [cago8](https://github.com/cago8)

## 📜 License

This project is open source and available under the MIT License.

## 🎓 Learning Outcomes

This project teaches:
- **Exception Handling:** Custom exceptions and error management
- **Object-Oriented Programming:** Classes, encapsulation, inheritance
- **Data Validation:** Input validation and business logic
- **Collection Management:** Working with Lists and data structures
- **File I/O:** Reading and writing file-based data
- **Search Algorithms:** Linear search and keyword matching
- **Date Handling:** Java Date/Time API usage
- **Real-World Modeling:** Library operations in code

## 📚 Real-World Applications

This system forms the foundation for:
- Library management software
- Inventory tracking systems
- Rental management applications
- Resource allocation systems
- Database-driven applications

---

**Made with ❤️ by Çağrı BİLGİNER**

*Organizing knowledge, one book at a time! 📖*
