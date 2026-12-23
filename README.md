# Libeary – Library Management System

**Libeary** is a Windows desktop library-management application built with **C# and Windows Forms**. It provides a graphical interface for managing book records, borrower information, and book-issue/return workflows, with a SQL Server LocalDB database for data storage.

The project is organized as a Visual Studio solution and was developed using the .NET Framework 4.7.2.

## Project Overview

The application is designed around a library staff workflow:

- Sign in to the application.
- Navigate between Books, Borrowers, Transactions, Settings, and About sections.
- Manage book catalogue records.
- Look up borrower and book information.
- Issue books to borrowers and process returns.
- Store application and library data in a local SQL Server database.

## Features and Application Sections

| Section | Purpose |
| --- | --- |
| **Login** | Checks the entered username and password against values stored in the database's `systemTable`. |
| **Books** | Adds book records, displays the catalogue, and deletes records through database stored procedures. |
| **Borrowers** | Provides a dedicated borrower section in the application interface. |
| **Transactions** | Contains workflows for checking book/borrower details and issuing or returning books. |
| **Settings** | Provides a settings section in the navigation interface. |
| **About** | Provides an About section. |

The main window uses a collapsible navigation panel and loads the individual sections as Windows Forms user controls.

### Book management

The Books section uses SQL Server stored procedures, including:

- `BooksAdd_SP` — adds a book record.
- `ShowAllBooksData_SP` — retrieves book records for display.
- `BooksDelete_SP` — deletes a book using its accession number.

The book form collects fields such as accession number, ISBN, title/name, author, publisher, and department ID.

### Borrowing and returning

The Transactions section is intended to associate books with borrowers and enforce a maximum of two borrowed books per borrower. The code includes operations for checking whether a book is already borrowed, assigning a book to a borrower's first or second book slot, and clearing that assignment when a book is returned.

**Implementation note:** the transaction workflow in the current source should be reviewed and tested before relying on it. Some SQL command types, query references, and control references appear inconsistent, and the repository does not include a complete documented database setup script for every stored procedure.

## Technology Stack

- **C#**
- **.NET Framework 4.7.2**
- **Windows Forms (WinForms)**
- **Microsoft SQL Server LocalDB**
- **ADO.NET / `System.Data.SqlClient`**
- **SQL stored procedures**
- **Visual Studio solution/project format**

No third-party NuGet packages are declared in the project file.

## Repository Structure

```text
Libeary/
├── Libeary.sln
├── .gitignore
└── Libeary/
    ├── Libeary.csproj
    ├── Program.cs
    ├── App.config
    ├── AppBody.cs
    ├── BooksUserControl1.cs
    ├── BorrowerUserControl1.cs
    ├── TransactionUserControl1.cs
    ├── SettingUserControl1.cs
    ├── AboutUserControl1.cs
    ├── login.cs
    ├── Database.mdf
    ├── Database_log.ldf
    ├── dbo.Table_4.sql
    ├── resources/
    └── Properties/
```

The `.Designer.cs` and `.resx` files accompanying the forms and user controls contain the Windows Forms UI layout and resources.

## Requirements

- Windows
- Visual Studio 2019 or later (or a compatible Visual Studio version with .NET Framework desktop development support)
- .NET Framework 4.7.2 Developer Pack / targeting pack
- SQL Server Express LocalDB

The application connection string uses LocalDB and attaches the database file from the application's data directory:

```text
Data Source=(LocalDB)\MSSQLLocalDB;
AttachDbFilename=|DataDirectory|\Database.mdf;
Integrated Security=True
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Ren2212/Libeary.git
cd Libeary
```

### 2. Open the solution

Open `Libeary.sln` in Visual Studio.

### 3. Check the database setup

The project includes `Database.mdf` and `Database_log.ldf`, and the project file is configured to copy these files to the build output directory.

Ensure SQL Server LocalDB is installed and that the database files can be attached by the application. The source also refers to stored procedures for book operations and transaction operations. Verify that the required tables and stored procedures exist in the included database before running the relevant screens.

The repository includes `dbo.Table_4.sql`, which defines a `transactions` table with references to the `books` and `systemTable` tables. This is a partial schema script, not a complete database initialization script.

### 4. Build and run

In Visual Studio:

1. Set `Libeary` as the startup project.
2. Select Debug or Release.
3. Build the solution.
4. Start the application.

The application opens the login form first.

## Database Notes

The application connects to a SQL Server LocalDB database using Windows integrated security. The code references entities including:

- `Books`
- `Borrowers`
- `systemTable`
- `transactions`

The login form reads the `UserName` and `Password` values from `systemTable`. The Books and Transactions sections call stored procedures to read or update records.

For a fresh installation, inspect the database schema and stored procedures in SQL Server Object Explorer. The repository currently does not provide a complete, standalone SQL script that recreates every table and stored procedure from scratch.

## Current Development Status and Limitations

This repository is an academic desktop application project. The codebase contains the main forms and navigation structure, but some sections are less complete than others.

- The Books section contains add, list, and delete database operations.
- The Borrowers and Settings user controls currently have little or no business logic in their code-behind files.
- The Transactions section contains issue/return logic, but the current implementation has apparent inconsistencies that require debugging and validation.
- Database setup depends on the included LocalDB files and stored procedures; a full schema/setup guide is not included.
- The login implementation compares credentials retrieved from the database directly with the entered values. It should be upgraded to use secure password hashing and parameterized queries before any real-world use.
- Some database operations construct SQL statements by concatenating input values. Parameterized SQL should be used to reduce SQL injection risk.
- Database connections and readers should be managed with `using` blocks, and error handling should ensure connections are always closed.
- The project targets .NET Framework 4.7.2 and is intended for Windows.

## Possible Improvements

- Provide a complete database creation and migration script, including all tables and stored procedures.
- Complete borrower registration, editing, searching, and deletion.
- Correct and test the issue/return transaction logic.
- Add transaction history, due dates, overdue tracking, and reporting.
- Use parameterized SQL for all database queries.
- Store passwords using a modern password-hashing algorithm with unique salts.
- Add role-based access control and input validation.
- Separate database access from UI code to improve maintainability and testability.
- Add automated tests for book and borrower operations.

## License

No license is currently specified in the repository. Unless a license is added, the project remains subject to the applicable default copyright rules.
