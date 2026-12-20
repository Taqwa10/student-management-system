# Student Management System

A relational database application for a college's academic operations:
students, departments, levels, courses, exam attempts, marks and results,
with role-based access.

**Stack:** Oracle Database 19c, SQL, PL/SQL, Oracle APEX 24.1
 
## Features
- Final mark calculated automatically by PL/SQL (function and triggers)
- Pass/fail rule (pass mark 60) kept in one function
- A trigger rejects any mark above its component's maximum
- Role-based access: Student, Registration, Teacher, Academic Admin, System Admin
- Students see only their own results
- Dashboard with searchable course cards

### Dashboard
Course cards with filters for department, level and semester.

![Dashboard](https://github.com/Taqwa10/student-management-system/blob/main/Dashboard.png)

### Results
Final mark, PASS/FAIL and approval status. A student sees only their own rows.

![Results](https://github.com/Taqwa10/student-management-system/blob/main/Results.png)

## Database objects
| Object | Purpose |
|---|---|
| GET_FINAL_MARK | Sums the marks of one exam attempt |
| IS_PASSED | Returns PASS if the mark is 60 or more, otherwise FAIL |
| TRG_CHECK_MARK_MAX | Rejects a mark above the component maximum |
| TRG_UPDATE_FINAL_MARK | Recalculates the final mark when marks change |
| V_STUDENT_RESULTS | Results view used by the Results page |
| V_COURSE_CARDS | Course view used by the Dashboard |

## Repository files
| File | Content |
|---|---|
| [sql/student_system_ddl.sql](https://github.com/Taqwa10/student-management-system/blob/main/student_system_ddl.sql) | Tables, views, functions, triggers |
| [apex/f100.sql](https://github.com/Taqwa10/student-management-system/blob/main/f100.sql) | Exported APEX application |

## How to run
1. Create a free workspace at https://apex.oracle.com, or use your own Oracle 19c with APEX 24.1.
2. In SQL Workshop, run `sql/student_system_ddl.sql`.
3. In App Builder, choose **Import** and upload `apex/f100.sql`.
4. Add your own data (roles, levels, departments, courses, students) through SQL Workshop.
5. Create APEX users whose usernames match the USERNAME values in the USERS table.

Sample data is not included in this repository.

## Future work
GPA calculation, promotion rules, audit log, password hashing.
