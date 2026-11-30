# Project State Summary (`bibliotheque`)

> **Snapshot Date:** 2026-11-30  
> **Repository Root:** `/home/simon/school/techno/aislop/420-5G4-ML/agent`

## 1. Overview

`bibliotheque` is a C++17 console application for managing a personal library (_Système de Gestion de Bibliothèque Personnelle_). The source code, identifiers, and comments are written in English, while the CLI menus, prompts, and documentation are in French.

- **Build System:** CMake (`>= 3.21`) targeting C++17 (`-Wall -Wextra -Wpedantic`)
- **Environment:** VS Code Dev Container configuration present in `.devcontainer/` (`Dockerfile`, `devcontainer.json`, `reinstall-cmake.sh`)
- **Tests:** None currently present

---

## 2. Current Build & Git Status

- **Git Branch:** `main` at commit `5053004` (_Premier commit_)
- **Uncommitted Changes:** `.gitignore` has been modified locally to ignore `skills/` in addition to `build/*`.
- **Compilation Check:** All `.cpp` files pass syntax and strict warning checks cleanly with `g++ -std=c++17 -Wall -Wextra -Wpedantic -fsyntax-only *.cpp` (0 errors, 0 warnings).
- **Existing `build/` Directory:** Contains CMake/Ninja artifacts previously generated inside a devcontainer (`/workspaces/420-5G4-ML/agent/build`), so running `cmake --build build` directly on the host fails due to a `CMakeCache.txt` path mismatch. No compiled `bibliotheque` binary is currently built in `build/`. Reconfiguring CMake on the host is required before building locally.

---

## 3. Project Structure & Implemented Features

| Component             | Files                              | Responsibility & Status                                                                                                                                                                                                               |
| :-------------------- | :--------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Entry Point / CLI** | `main.cpp`                         | Parses `--data-dir` / `-d <dir>`, loads data on startup, runs interactive menu (`0`–`13`), auto-saves on exit (`0`).                                                                                                                  |
| **Library Core**      | `library.h`, `library.cpp`         | Owns `Book` and `User` collections via `std::vector<std::unique_ptr<...>>`. Supports add/remove book, ISBN lookup, case-insensitive substring search (title/author), add/find user, checkout/return, console display, and statistics. |
| **Book Model**        | `book.h`, `book.cpp`               | Stores `title`, `author`, `isbn`, `isAvailable`, `borrowerId`. Handles checkout/return state and pipe-delimited (`\|`) serialization.                                                                                                 |
| **User Model**        | `user.h`, `user.cpp`               | Stores `name`, `userId`, and `borrowedBooks` (vector of ISBNs). Handles borrow/return tracking and pipe/comma-delimited serialization.                                                                                                |
| **Persistence**       | `filemanager.h`, `filemanager.cpp` | Loads/saves `books.txt` and `users.txt`, checks file existence, and creates `.backup` copies via `std::filesystem::copy_file`.                                                                                                        |
| **Sample Data**       | `data/books.txt`, `data/users.txt` | 41 French classic books (27 available, 14 borrowed) and 25 users (`USR001`–`USR025`).                                                                                                                                                 |
| **Documentation**     | `README.md`                        | Brief French build and execution instructions.                                                                                                                                                                                        |

---

## 4. Known Issues, Bugs & Technical Debt

### Functional / Runtime Bugs

1. **Uncaught exception on repeated backups (`filemanager.cpp`):** `FileManager::createBackup()` calls `filesystem::copy_file` without `filesystem::copy_options::overwrite_existing`. Running backup (menu option `13`) a second time when `.backup` files already exist will throw `std::filesystem::filesystem_error` and terminate the program.
2. **Broken persistence when `-d` / `--data-dir` is omitted (`main.cpp`):** If started without `-d` or `--data-dir`, `booksFile` and `usersFile` remain empty strings (`""`), causing load and save operations to fail.
3. **Orphaned borrowed ISBNs when removing a book (`library.cpp`):** `Library::removeBook()` erases a book without checking whether it is checked out or removing its ISBN from the borrowing user's `borrowedBooks` list.
4. **Input pause double-Enter bug (`main.cpp`):** `pauseForInput()` calls `cin.ignore()` followed by `cin.get()`. After menu actions that read via `getline()` (`getInput()`), no leftover newline exists in the stream, forcing the user to press Enter twice (and eating the first character if anything else is typed).
5. **Sample data inconsistency (`data/books.txt` & `data/users.txt`):**
    - `data/books.txt` marks _Corinne_ (`9782070360086`) as available (`1`) and _Indiana_ (`9782070360093`) as borrowed by `USR010`.
    - `data/users.txt` lists `9782070360086` (_Corinne_) under `USR010` (Thomas Blanc) instead of `9782070360093`.

### Data & Validation Gaps

- **No delimiter sanitization:** Entering `|` (or `,` in user data) in titles, authors, names, ISBNs, or IDs will corrupt the flat-file format.
- **No empty-input validation:** Blank titles, authors, ISBNs, user names, and user IDs are accepted.
- **UTF-8 / `tolower` handling (`library.cpp`):** `std::transform` uses `::tolower` directly on `char` (undefined behavior for negative/non-ASCII bytes and does not fold accented French characters like `É`/`é`).

### Code Quality & Cleanup

- `using namespace std;` appears in all header files (`book.h`, `user.h`, `library.h`, `filemanager.h`).
- `clearScreen()` in `main.cpp` is defined (using `system("cls || clear")`) but never called.
- Minor display typo in `Book::toString()` (`book.cpp`): `"Statu: "` instead of `"Statut: "`.
- No unit or integration test suite exists.
