# 🎬 Movie Management System

## 📌 Project Description
The Movie Management System is a menu-driven Java application that allows users to manage movie records efficiently using Java Collections and Exception Handling.

It uses a HashMap to store movie details, where the Movie ID acts as the key and the Movie object acts as the value.

## 🚀 Features

1. **Add Movie** – Add new movie details.
2. **Display All Movies** – Display all available movie records.
3. **Search Movie** – Search for a movie using its Movie ID.
4. **Update Movie** – Modify existing movie details.
5. **Delete Movie** – Remove a movie record using its ID.
6. **Search by Genre** – Find movies based on their genre.
7. **Duplicate Movie ID Handling** – Prevent adding movies with an existing ID.
8. **Invalid Ticket Price Handling** – Reject ticket prices less than or equal to zero.
9. **Custom Exception Handling** – Handle movie-related errors using user-defined exceptions.

## 🛠️ Technologies Used

- Java
- Eclipse IDE
- HashMap
- Java Collections Framework
- Exception Handling
- Custom Exceptions
- Scanner Class

## 📂 Project Structure

```text
MovieManagementSystem
│
└── src
    └── com
        └── Dec08
            └── MovieManagementSystem.java
```

## 🎯 Movie Attributes

Each movie contains the following details:

- Movie ID
- Movie Name
- Director Name
- Genre
- Ticket Price

## ⚙️ Exception Handling

The application uses three custom exceptions:

| Exception | Purpose |
|---|---|
| MovieNotFoundException | Handles invalid movie IDs. |
| DuplicateMovieException | Prevents duplicate movie IDs. |
| InvalidPriceException | Handles invalid ticket prices. |

It also handles `InputMismatchException` for invalid user input.

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open Eclipse IDE.
3. Import the project into Eclipse.
4. Open `MovieManagementSystem.java`.
5. Run the program as a Java Application.
6. Select an option from the menu and manage movie records.

## 📋 Application Menu

```text
===== MOVIE MANAGEMENT SYSTEM =====

1. Add Movie
2. Display All Movies
3. Search Movie
4. Update Movie
5. Delete Movie
6. Search By Genre
7. Exit

Enter Choice:
```

## 📚 Concepts Practised

- Object-Oriented Programming (OOP)
- Classes and Objects
- Constructors
- HashMap and Map Interface
- Iteration using Enhanced For Loop
- CRUD Operations
- User-Defined Exceptions
- Try-Catch Blocks
- Switch Case
- Do-While Loop

## 👩‍💻 Author

Developed as a Java practice project to understand Collections, CRUD operations, and Exception Handling.

---

⭐ If you find this project useful, feel free to explore and learn from it!
