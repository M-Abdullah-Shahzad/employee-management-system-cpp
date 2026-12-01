# Employee Management System — C++

![Language](https://img.shields.io/badge/Language-C%2B%2B-blue?logo=cplusplus) ![Type](https://img.shields.io/badge/Type-Console%20Application-lightgrey)

A C++ console project for practising employee-record management and file-handling concepts. The repository root contains the compressed project archive **`PAYROLL DSA.rar`**; extract it to inspect the source before compiling.

## Intended operations
- **Add** employee records.
- **Search** records.
- **Update** existing information.
- **Delete** records.
- **Display** stored records.

The exact record fields and persistence format should be confirmed from the extracted source.

## High-level flow

```mermaid
flowchart TD
 A[Start] --> B[Show menu]
 B --> C{Choose operation}
 C -->|Add| D[Capture employee data]
 C -->|Search| E[Find record]
 C -->|Update| F[Edit record]
 C -->|Delete| G[Remove record]
 C -->|Display| H[List records]
 D --> I[Save using file handling]
 E --> B
 F --> I
 G --> I
 H --> B
 I --> B
```

## Requirements
- C++ compiler: GCC, Clang or MSVC.
- RAR extraction utility.
- Terminal or C++ IDE.

## Installation and run
```bash
git clone https://github.com/M-Abdullah-Shahzad/employee-management-system-cpp.git
cd employee-management-system-cpp
```

1. Extract `PAYROLL DSA.rar`.
2. Locate the C++ file containing `main()`.
3. Compile using the actual source filename(s). Example for a single-file program:

```bash
g++ -std=c++17 -Wall -Wextra -pedantic main.cpp -o employee-management
```

`main.cpp` is an example name only. Include all required source files if the project is multi-file.

Run:

```powershell
# Windows
.\employee-management.exe
```

```bash
# macOS/Linux
./employee-management
```

## Manual test cases
No automated test suite or extracted source tree is documented at the repository root. Verify these scenarios after building:

| Scenario | Action | Expected behaviour |
|---|---|---|
| Add | Enter valid employee details | Record is accepted and saved |
| Search existing | Search a known ID | Matching record is displayed |
| Search missing | Search an unknown ID | Clear not-found response |
| Update | Change a field | Updated value appears on next read |
| Delete | Delete an existing ID | Record no longer appears |
| Persistence | Restart application | Saved records remain |
| Invalid input | Enter invalid menu/data | Program handles input safely |

These are proposed manual tests, not claimed test results.

## Suggested improvements
Validate required fields and unique IDs, handle file errors, separate UI/business logic/persistence, and add automated tests.

## License
No license is declared.
