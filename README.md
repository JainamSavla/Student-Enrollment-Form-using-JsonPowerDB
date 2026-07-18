# Student Enrollment Form

Micro project for the "Introduction to JsonPowerDB - V2.0" course.

A simple web form to add and update student records, built using JsonPowerDB (JPDB) as the backend database.

## ScreenShots
<img width="693" height="772" alt="image" src="https://github.com/user-attachments/assets/6a85b46a-a977-4828-af1f-eec070223c71" />
<img width="1599" height="708" alt="image" src="https://github.com/user-attachments/assets/00e01696-9a05-49d7-9c7d-e4817b3de17f" />

## What it does

- Stores student records in the `STUDENT-TABLE` relation of the `SCHOOL-DB` database.
- Fields: Roll No (primary key), Full Name, Class, Birth Date, Address, Enrollment Date.
- On page load, only the Roll No field is active. Everything else is disabled.
- When you enter a Roll No and move to the next field:
  - If it's a new roll number, the rest of the form unlocks and the **Save** button is enabled.
  - If the roll number already exists, its data is loaded into the form (Roll No field gets locked) and the **Update** button is enabled instead.
- All fields are required before Save/Update will go through.
- **Reset** clears the form back to the starting state.

## Tech used

- HTML
- CSS
- JavaScript (vanilla, no frameworks)
- JsonPowerDB REST API for the database

## How to run it

Because the form calls the JsonPowerDB API directly from the browser, it needs to be served over `http://localhost` rather than opened as a plain file (opening it with `file://` will cause the API calls to fail).

**Using VS Code:**
1. Open the project folder in VS Code.
2. Install the "Live Server" extension if you don't have it.
3. Right-click `student-enrollment.html` → **Open with Live Server**.

**Using Python:**
```
python -m http.server 8000
```
Then open `http://localhost:8000/student-enrollment.html` in your browser.

## Notes

- The connection token in the code is tied to my JsonPowerDB account. Replace `TOKEN` at the top of the script with your own to use it against a different account.
- `SCHOOL-DB` and `STUDENT-TABLE` are created automatically by JPDB the first time a record is saved — no manual setup needed beforehand.
