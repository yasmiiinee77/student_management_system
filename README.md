[readme.md](https://github.com/user-attachments/files/35925315/readme.md)
# **Student Grade Management System** 

KH4001ENG Engineering Programming and Applications - Coursework Portfolio 2026/2027 

# **1. System Description** 

The Student Grade Management System is a Python-based application developed to help teachers manage student records and academic grades efficiently. 

The system allows teachers to create and manage student records, enter and process grades, calculate student averages, and store and retrieve student information from a text file. The system is designed to run on a Raspberry Pi using only the standard Python library. 

# **Objectives** 

The main objectives of this project are: 

- To develop a functional student management system using Python. 

- Apply object-oriented programming (classes, encapsulation, inheritance, overriding) 

- Manage student information and grades. 

- Implement and use a sorting algorithm 

- Store and retrieve data safely using files 

- Test the system with unit tests 

- Use Git/GitHub for version control and deploy on a Raspberry Pi 

# **Features** 

- Two student types: undergraduate (major) and graduate (program title) 

- Grades are private and validated (must be 0-100) 

- Average and letter grade calculation (handles students with no grades) 

- Sort students by average grade, ascending 

- Save to / read from students.txt; a missing file does not crash the program 

- Simple numbered menu for non-technical users 

# **Requirements** 

- Python 3.8 or later (no external packages) 

- Raspberry Pi OS (or any Linux/Windows/macOS system with Python 3) 

# **Installation** 

# **Option A: Clone from GitHub** 

1. Make sure Python 3 is installed: 

2. python3 --version 

3. Clone the repository: 

4. git clone https://github.com/<your-username>/<your-repo>.git 

5. cd <your-repo> 

6. No packages need to be installed. The program uses only the Python standard library. 

# **Option B: Manual setup on the Raspberry Pi** 

1. Make sure Python 3 is installed: 

2. python3 --version 

3. Create a directory and a file inside it: 

4. mkdir student-grade-system 

5. cd student-grade-system 

6. nano student_grade_system.py 

7. Paste the system code, then save and exit (Ctrl+O, Enter, Ctrl+X). 

8. Run the program: 

# 9. python3 student_grade_system.py 

10.No packages need to be installed. The program uses only the Python standard 

library. 

# **2. Code Breakdown** 

The whole system is in one file, student_management_system.py; it includes the program code and testing. 

The application is developed using object-oriented programming. It consists of a base class and two subclasses that represent different types of students. 

# **Sections inside student_grade_system.py** 

|**Section**|**Milestone**|**s**<br>**Contents**|
|---|---|---|
|Student|1, 3|Base class with name, student_id and a private<br>__grades list|
|get_grades()|3|Returns a copy of the grades|
|add_grades(*grades)|3|Adds grades; raises ValueError if any grade is<br>not a number between 0 and 100|
|calculate_average()|3|Average of the grades, or 0.0 if there are none|
|calculate_grade()|3|Letter result: A (70+), B (60+), C (50+), D (40+), F<br>(below 40), N/A (no grades)|
|display_info()|3|Prints the student's details|
|UndergraduateStudent|4|Inherits Student; adds major; overrides<br>display_info()|
|GraduateStudent|4|Inherits Student; adds program_title; overrides<br>display_info()|
|Grades_sort(students)|6|Returns a new list sorted by average, ascending<br>(insertion sort)|
|save_students(students,|7|Writes one student per line; file closed|



|**Section**<br>|**Mileston**|**es**<br>**Contents**|
|---|---|---|
|filename)||automatically with with|
|read_students(filename)|7|Reads students back; returns an empty list if<br>the file is missing; skips corrupted lines|
|TestGrades, TestSorting,<br>TestFiles|8|Unit tests (see section 4)|
|run_demo()|5|One student per class, three grades each|
|main() and menu helpers|9|Teacher menu: add student, enter grades, save,<br>retrieve|



# **3. Usage** 

python3 student_grade_system.py 

Menu options: 

- **Option Action** 

- 1 Add a student (name, ID, type, major or program) 

- 2 Enter grades for a student by ID (blank line to finish) 

- 3 Show all students 

- 4 Show students sorted by average, ascending 

- 5 Save records to students.txt 

- 6 Retrieve records from students.txt 

- 7 Load two demo students 

- 8 Exit 

- 9 Run the unit tests 

# **4. Testing** 

Run all tests from the project folder (or choose option 9 in the menu): 

python3 student_grade_system.py test 

|**Test**|**Verifies**|
|---|---|
|test_valid_grades_correct_average|Valid grades give the correct average|
|test_boundary_grades_accepted|0 and 100 are accepted|
|test_invalid_grades_rejected|-1, 101, text and None are rejected|
|test_no_grades_handled|No grades gives average 0.0 and result "N/A"|
|test_sorted_ascending|Students are sorted lowest to highest average|
|test_file_read_correctly|Saved data is read back with the correct type, details<br>and grades|
|test_missing_file_does_not_crash|A missing file returns an empty list with a message|



All 7 tests pass. 

# **5. Deployment (Raspberry Pi)** 

1. Check Python is installed: 

2. python3 --version 

3. Clone the repository: 

4. git clone https://github.com/<your-username>/<your-repo>.git 

5. cd <your-repo> 

6. Run the tests: 

7. python3 student_grade_system.py test 

8. Start the application: 

9. python3 student_grade_system.py 

- 10.Verify on the device: add a student, enter grades, save (option 5), exit, restart, retrieve (option 6) and confirm the data is back. Check the file with cat students.txt. 

To update the Pi after changes: git pull. 

Tested on: <Raspberry Pi model / OS version / Python version - fill in> 

# **6. Git Workflow** 

git init 

git add . 

git commit -m "Milestone N: description" 

git branch -M main 

git remote add origin https://github.com/<your-username>/<your-repo>.git 

git push -u origin main 

Commit after each milestone. 

# **7. Declaration of AI Use** 

I declare that Generative AI was used to support [state purpose, e.g. code structure and README layout]. The use of AI-generated content did not exceed 40% of the submitted work. I have independently reviewed and verified all technical content, sources, references, calculations, engineering decisions, and submitted work. 

