# Library Management System

A small Java library, written for a university lab in 2023 to practise custom exceptions, file reading and collections.

- Books are read from a text file and need a 13-digit ISBN.
- A loan is refused if the book does not exist, is already on loan or has a due date in the past. Each case has its own message.
- Books can be returned and searched by title, and the catalog shows who has what.

`Library` holds the books and loans, `BookValidator` and `LoanValidator` check the rules, and the `exception` package has the custom exceptions.

## Run

Needs JDK 8 or newer. `src/main/Main.java` still has two things from the original lab, so change them first:

- The path to `Input.txt` is fixed to my old computer. Replace it with `src/main/Input.txt`.
- The due dates are from 2023, so every loan is refused. Move them to the future.

```bash
git clone https://github.com/cagribilginer/LibraryManagementSystem.git
cd LibraryManagementSystem
javac -d out src/*/*.java
java -cp out main.Main
```
