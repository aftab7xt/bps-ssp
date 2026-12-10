# bps-ssp

**Basic Programming Skills – Subject Specific Project**

An **Employee Payroll Management System** written in C. It is a menu-driven console program that stores employee records in a text file and prints an itemised payslip for any employee.

| | |
|---|---|
| **Project No.** | 48 |
| **Subject** | Basic Programming Skills (BTCSTES101) |
| **Institute** | Gandhi Institute For Technology (GIFT), Bhubaneswar |
| **University** | Biju Patnaik University of Technology (BPUT), Odisha |
| **Semester** | 1st Semester, B.Tech |
| **Project Guide** | Dr. Sujit Kumar Panda |
| **Head of Department** | Bismitamanjari Biswal |

## Team

| Roll No. | Name | Registration No. |
|---|---|---|
| 55 | Shaikh Aftab Alli | T202616860 |
| 35 | Mir Mahammad Fawad Alam | T202617131 |
| 54 | Sourabh Kumar | T202618153 |

## Features

- Add an employee (ID, name, basic salary). A duplicate ID is rejected.
- View all employees in a formatted table.
- Generate a payslip with HRA, DA, gross salary, PF, tax and net salary.
- Records are saved to `employees.txt`, so they are still there after the program is closed.

## Getting started

You need a C compiler such as [GCC](https://gcc.gnu.org/).

```bash
gcc employee_management_system.c -o employee_management_system
./employee_management_system
```

On Windows, run `employee_management_system` (or `employee_management_system.exe`) instead of `./employee_management_system`.

The program creates `employees.txt` in the folder it is run from the first time you add an employee. Delete that file to start with an empty list.

## Usage

```
===== EMPLOYEE PAYROLL SYSTEM =====
1. Add employee
2. View all employees
3. Generate payslip
4. Exit
Enter your choice:
```

### Sample payslip

```
========== PAYSLIP ==========
ID           : 102
Name         : Anita Sahu
Basic salary : 60000.00
HRA (20%)    : 12000.00
DA (10%)     : 6000.00
Gross salary : 78000.00
PF (12%)     : 7200.00
Tax          : 3900.00
-----------------------------
Net salary   : 66900.00
=============================
```

## Salary rules

The percentages are sample values chosen to demonstrate the calculation. They are not official rates.

| Component | Rule |
|---|---|
| HRA | 20% of basic |
| DA | 10% of basic |
| Gross salary | Basic + HRA + DA |
| PF | 12% of basic |
| Tax | 5% of gross, only if gross is above Rs. 50,000 |
| Net salary | Gross − PF − Tax |

## How it works

| Function | Purpose |
|---|---|
| `main()` | Shows the menu in a loop and calls the other functions |
| `loadData()` | Reads the saved employees from `employees.txt` at start-up |
| `saveData()` | Writes all employees to `employees.txt` after each addition |
| `addEmployee()` | Reads a new employee, checks for a duplicate ID and saves it |
| `viewEmployees()` | Prints all employees in a table |
| `generatePayslip()` | Calculates the salary components and prints the payslip |

Employees are kept in an array of `struct Employee` (ID, name, basic salary). Each line of `employees.txt` holds one employee in the form `id,name,salary`:

```
101,Ravi Das,30000.00
102,Anita Sahu,60000.00
```

## Repository contents

| File | Description |
|---|---|
| `employee_management_system.c` | Source code of the program |
| `BPS_SSP_Report_Employee_Payroll_System.docx` | Project report |
| `README.md` | This file |

## Limitations

- No option to update or delete an employee yet.
- Stores at most 50 employees.
- Does not check for non-numeric input (typing a letter where a number is expected makes the program misbehave).
- A name containing a comma is not read back correctly, because a comma separates the fields in the file.

## Concepts used

Structures, arrays, loops, `switch`, user-defined functions and text file handling (`fopen`, `fprintf`, `fscanf`, `fclose`).
