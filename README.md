STUDENT ATTENDANCE MANAGEMENT SYSTEM

INTRODUCTION :

The Student Attendance Management System is a simple Python-based application designed to efficiently manage and track student attendance.

FEATURES:

🔹Add new students.
 
🔹Mark attendance (Present/Absent).
 
🔹Store attendance records.
 
🔹Calculate attendance percentage.
 
🔹Identify students with low attendance (<75%).
 
🔹Display full attendance report.

 HOW TO RUN :

 🔹 Step 1:

Open Python IDLE (or any editor like VS Code).

🔹 Step 2:

Copy your code and paste it into a new file.

🔹 Step 3:

Save the file as
👉 attendance.py

🔹 Step 4:

Click Run → Run Module.

PROGRAM:
```
students = {}

def add_student():
    name = input("Enter student name: ")
    students[name] = []
    print("Student added!")

def mark_attendance():
    name = input("Enter student name: ")
    if name in students:
        status = input("Enter P for Present / A for Absent: ")
        students[name].append(status.upper())
    else:
        print("Student not found!")

def show_attendance():
    for name, record in students.items():
        total = len(record)
        present = record.count('P')
        percentage = (present / total * 100) if total > 0 else 0
        
        print("\nName:", name)
        print("Attendance:", record)
        print("Percentage:", round(percentage, 2), "%")
        
        if percentage < 75:
            print("⚠️ Low Attendance!")

while True:
    print("\n1.Add Student 2.Mark Attendance 3.View Report 4.Exit")
    choice = int(input("Enter choice: "))
    
    if choice == 1:
        add_student()
    elif choice == 2:
        mark_attendance()
    elif choice == 3:
        show_attendance()
    else:
        break
```

OUTPUT:

<img width="862" height="558" alt="image" src="https://github.com/user-attachments/assets/0abf96d3-582e-4f31-8fe1-3453f2f5e2da" />


RESULT: 

The Student Attendance Management System is a simple Python-based application designed to efficiently manage and track student attendance was successfully completed.

