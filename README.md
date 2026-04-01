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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Attendance System</title>
    <style>
        body { font-family: sans-serif; margin: 20px; line-height: 1.6; }
        #output { background: #f4f4f4; padding: 10px; border-radius: 5px; margin-top: 20px; }
        .warning { color: red; font-weight: bold; }
    </style>
</head>
<body>

    <h2>Student Attendance System</h2>

    <input type="text" id="name" placeholder="Enter student name">
    <br><br>

    <button onclick="addStudent()">Add Student</button>
    <button onclick="markAttendance('P')">Mark Present</button>
    <button onclick="markAttendance('A')">Mark Absent</button>
    <button onclick="showReport()">Show Report</button>
    <button onclick="clearAll()">Reset All</button>

    <pre id="output">Report will appear here...</pre>

    <script>
        let students = {};

        // Helper function to get name and clear input
        function getName() {
            let nameInput = document.getElementById("name");
            let name = nameInput.value.trim();
            // Optional: convert to lowercase to avoid duplicate entries with different casing
            return { name, nameInput };
        }

        function addStudent() {
            let { name, nameInput } = getName();
            
            if (name === "") {
                alert("Please enter a name.");
                return;
            }

            if (!students[name]) {
                students[name] = [];
                alert(name + " added successfully!");
                nameInput.value = ""; // Clear input
            } else {
                alert("Student already exists!");
            }
        }

        // Consolidated Mark function
        function markAttendance(status) {
            let { name, nameInput } = getName();

            if (students[name]) {
                students[name].push(status);
                alert("Marked " + (status === 'P' ? "Present" : "Absent") + " for " + name);
                nameInput.value = ""; // Clear input
            } else {
                alert("Student not found! Please add them first.");
            }
        }

        function showReport() {
            let result = "--- ATTENDANCE REPORT ---\n\n";
            let hasData = false;

            for (let name in students) {
                hasData = true;
                let total = students[name].length;
                let present = students[name].filter(x => x === "P").length;
                let percent = total > 0 ? ((present / total) * 100).toFixed(1) : 0;

                result += "Name: " + name + "\n";
                result += "History: [" + students[name].join(", ") + "]\n";
                result += "Percentage: " + percent + "%\n";

                if (percent < 75 && total > 0) {
                    result += "⚠️ WARNING: Low Attendance!\n";
                }
                result += "--------------------------\n";
            }

            document.getElementById("output").innerText = hasData ? result : "No students registered.";
        }

        function clearAll() {
            if(confirm("Are you sure you want to delete all data?")) {
                students = {};
                document.getElementById("output").innerText = "Data cleared.";
            }
        }
    </script>

</body>
</html>
```

OUTPUT:

<img width="896" height="463" alt="image" src="https://github.com/user-attachments/assets/46da1db4-69d8-4a60-80d8-439f53cbc775" />


RESULT: 

The Student Attendance Management System is a simple Python-based application designed to efficiently manage and track student attendance was successfully completed.

