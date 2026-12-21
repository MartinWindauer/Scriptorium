# Scriptorium

A small Windows app for managing an association's library.

I built Scriptorium for my medieval reenactment association. Our collection ranges from historical novels to specialist literature. At our next meeting, I wanted to be able to see who had borrowed a book and when it was due back.

![Scriptorium's empty library on first launch](screenshots/bibliothek.png)

## Lend a book

1. Search by title, author, ISBN or barcode. If you have several copies, enter the full copy ID, such as `RB000017`.
2. Select the member, check the due date and confirm the loan.
3. The overview shows upcoming returns in yellow and overdue books in red. You can prepare a reminder and copy it into your email app.

The ISBN is optional. Every copy gets a unique nine-digit barcode. You can enter an existing barcode in the book editor and search for it by typing or scanning it.

## Screenshots

| Overview | Loans |
| --- | --- |
| ![Overview with no active loans](screenshots/uebersicht.png) | ![Loan screen before the first loan](screenshots/ausleihe.png) |
| **Members** | **Settings** |
| ![Empty member list](screenshots/mitglieder.png) | ![Loan periods, email templates and backups](screenshots/einstellungen.png) |

These screenshots show the German interface in version 1.3.4 before any books or members have been added.

## Try it

Download a file from [Releases](https://github.com/MartinWindauer/Scriptorium/releases/tag/v1.3.4) and run it on Windows 11 x64 with .NET Framework 4.8. The executables are unsigned.

| Edition | German | English |
| --- | --- | --- |
| Main application | [Scriptorium-de.exe](https://github.com/MartinWindauer/Scriptorium/releases/download/v1.3.4/Scriptorium-de.exe) | [Scriptorium-en.exe](https://github.com/MartinWindauer/Scriptorium/releases/download/v1.3.4/Scriptorium-en.exe) |
| Demo with sample data | [Scriptorium-Demo-de.exe](https://github.com/MartinWindauer/Scriptorium/releases/download/v1.3.4/Scriptorium-Demo-de.exe) | [Scriptorium-Demo-en.exe](https://github.com/MartinWindauer/Scriptorium/releases/download/v1.3.4/Scriptorium-Demo-en.exe) |

The main application starts with an empty library on a fresh installation. Both language editions use the same local library database. The demos share a separate local database and the same sample data: 850 fictional books, 100 fictional members and 42 sample loans. The English demo keeps the original sample book titles and names.


## Local data

Catalogue, member and loan records work offline. By default, Scriptorium keeps its SQLite database in `%LOCALAPPDATA%\Scriptorium`. In **Settings**, you can change the storage location, create or restore a backup, and manage book categories. Books from a deleted category move to **Uncategorised** (`Ohne Kategorie` in German). The database and backups are unencrypted.

A personal project by [Martin Windauer](https://github.com/MartinWindauer) · RixaLabs

C# · WPF · SQLite · Source code is private.

Rixa is a private character and is not open source.
