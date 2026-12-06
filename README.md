[readmefinal.md](https://github.com/user-attachments/files/35944411/readmefinal.md)

**Student Grade Management System**

KH4001ENG Engineering Programming and Applications - Coursework Portfolio 2026/2027

**1\. System Description**

The student management system is a Python-based application made to help teachers manage students effectively.

The system lets teachers add students, enter grades, calculate averages and letter grades, sort students by average, and save and retrieve student information to and from a text file.

**Objectives**

The main objectives of this project are:

- Implement a management system using Python programming language.
- Apply object-oriented programming concepts such as classes, inheritance, overriding, and encapsulation.
- Manage student information and grades.
- Implement a sorting algorithm to sort students based on their average grade.
- Store and retrieve student information safely.
- Test the program using unit tests.
- Deploy the Python application on a Raspberry Pi.

**Features**

- Two types of students (Graduate student, Undergraduate student).
- Grades are private and between 0 and 100 (invalid grades are rejected).
- Average and letter grade calculation.
- Sort students using a sorting algorithm.
- Student information and academic grades are saved to and retrieved from a text file.
- Simple numbered menu interface for non-technical users.

**Requirements**

- Python 3.8 or later (no external packages).
- Raspberry Pi OS (or any Linux/Windows/macOS system with Python 3)

**Installation**

**Option A: Clone from GitHub**

1. Make sure Python 3 is installed
2. python3 --version
3. Clone the repository:

git clone <https://github.com/yasmiiinee77/student_management_system.git>

4. cd student_management_system
5. No packages need to be installed. The program uses only the Python standard library.

**Option B: Manual setup on the Raspberry Pi**

1. Make sure Python 3 is installed
2. python3 --version
3. mkdir student_grade_system
4. cd student_grade_system
5. nano student_grade_system.py
6. Paste the system code, save it, and exit (Ctrl +O, Enter, Ctrl +X).
7. Run the program: python3 student_grade_system.py
8. No packages need to be installed. The program uses only the Python standard library.

**2\. Code Breakdown**

- The code consists of a base class (Student).
- Subclasses (UndergraduateStudent, GraduateStudent)
- The base class contains common information shared by both student types.
- The two subclasses inherit from the Student class and add specific attributes such as major and program title

The system applies key OOP concepts:

- Encapsulation: Grades are stored as private data and accessed through methods.
- Inheritance: UndergraduateStudent and GraduateStudent inherit from Student.
- Method overriding: Each subclass provides its own version of display_info().

**Main Functions:**

| **Function**                       | **Description**                                                                         |
| ---------------------------------- | --------------------------------------------------------------------------------------- |
| add_grades( )                      | Add grades to a student after validating that they are numeric values between 0 and 100 |
| get_grades( )                      | Returns a copy of the grades                                                            |
| calculate_average( )               | Calculate the student's average grade                                                   |
| calculate_grade( )                 | Calculate student letter grade                                                          |
| display_info( )                    | Prints student's details                                                                |
| grades_sort( )                     | Sort students based on their average grade                                              |
| save_students( )                   | Save students' information to a text file                                               |
| read_students( )                   | Retrieve student information from a text file                                           |
| TestGrades, TestSorting, TestFiles | Unit tests                                                                              |
| main( ) and menu helpers           | Teacher menu: add student, enter grades, save and retrive                               |

**3\. Unit Testing**

- All unit tests are included in the application file.
- The tests are used to test functionality and verify that the system handles different inputs correctly.

**Test Cases**

| Test Case                         | What it verifies                                       |
| --------------------------------- | ------------------------------------------------------ |
| test_valid_grades_correct_average | Valid grades give the correct average                  |
| test_invalid_grades_rejected      | Accepts only values between 0 and 100                  |
| test_no_grades_handled            | Student with no grades is handled correctly            |
| test_sorted_ascending             | Sort students ascendingly based on their average grade |
| test_file_read_correctly          | Saved data is read back correctly                      |
| test_missing_file_does_not_crash  | A missing file does not crash the program              |

All tests are passed.

**4\. Usage**

Run the application using the command below. The teacher can then select an option from the menu to manage student records and grades.

python3 student_grade_system.py

Menu options:

| **Option** | **Action**                                              |
| ---------- | ------------------------------------------------------- |
| 1          | Add a student (name, ID, type, major or program)        |
| 2          | Enter grades for a student by ID (blank line to finish) |
| 3          | Show all students                                       |
| 4          | Show students sorted by average, ascending              |
| 5          | Save records to students.txt                            |
| 6          | Retrieve records from students.txt                      |
| 7          | Exit                                                    |

**6\. Deployment on Raspberry Pi**

The application was deployed and tested on a Raspberry Pi.

1. The application file was transferred to the Raspberry Pi.
2. Python 3 was used to run the application.
3. The program was executed using:

python3 student_grade_system.py

4. The main functions were tested on the Raspberry Pi, including adding students, entering grades, saving records, and retrieving saved records.

The application ran successfully on the Raspberry Pi**.**

**7\. Declaration of AI Use**

I declare that Generative AI was used to support code structure and README layout. The use of AI-generated content did not exceed 40% of the submitted work. I have independently reviewed and verified all technical content, sources, references, calculations, engineering decisions, and submitted work.
