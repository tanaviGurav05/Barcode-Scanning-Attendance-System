# Barcode-Scanning-Attendance-System # Barcode Scanning Attendance System

## Project Overview

The Barcode Scanning Attendance System is a software application designed to automate the attendance management process using barcode technology. Instead of maintaining attendance manually, the system scans a unique barcode assigned to each student or employee and automatically records their attendance in a database.

The system helps reduce manual work, save time, minimize attendance errors, and maintain accurate attendance records. Administrators can manage student or employee details, generate barcode IDs, scan barcodes, and view attendance reports.

## Objectives

- Automate the traditional manual attendance process.
- Generate a unique barcode for every student or employee.
- Record attendance through barcode scanning.
- Store attendance details securely in a database.
- Prevent duplicate attendance entries.
- Generate daily, weekly, and monthly attendance reports.
- Provide an easy-to-use interface for administrators.

## Key Features

- Student or employee registration.
- Unique barcode generation.
- Barcode scanning using a camera or barcode scanner.
- Automatic attendance recording with date and time.
- Duplicate attendance prevention.
- Attendance history management.
- Search and filter attendance records.
- Daily and monthly attendance reports.
- Admin dashboard for attendance management.
- Export attendance records to CSV or Excel.

## Technologies Used

- Programming Language: Python
- Frontend: Streamlit or HTML, CSS and JavaScript
- Backend: Python / Flask
- Database: SQLite or MySQL
- Barcode Generation: python-barcode
- Barcode Scanning: OpenCV and pyzbar
- Data Processing: Pandas
- Development Environment: Visual Studio Code

*Note: Update the technologies according to the tools actually implemented in your project.*

## Algorithms and Techniques

- Barcode Encoding and Decoding
- Image Processing
- QR/Barcode Detection
- Database Management
- Duplicate Record Validation
- Date and Time-Based Attendance Tracking
- Data Filtering and Report Generation

## System Workflow

1. Admin registers students or employees in the system.
2. The system generates a unique barcode for each registered person.
3. The barcode is assigned to the respective student or employee.
4. The user presents their barcode for scanning.
5. The system detects and decodes the barcode.
6. The decoded ID is checked against the database.
7. If the ID is valid, attendance is recorded with the current date and time.
8. The system checks for duplicate attendance entries.
9. Admin can view attendance records and generate reports.

## Main Modules

### 1. Admin Module
- Admin login.
- Manage student or employee details.
- View attendance records.
- Generate attendance reports.

### 2. Registration Module
- Add new students or employees.
- Store personal and identification details.
- Generate unique identification numbers.

### 3. Barcode Generation Module
- Generate a unique barcode for each registered person.
- Save and download barcode images.
- Associate each barcode with a database record.

### 4. Barcode Scanning Module
- Capture barcode images through a scanner or camera.
- Decode barcode information.
- Validate the scanned identification number.

### 5. Attendance Management Module
- Automatically record attendance.
- Store attendance date and time.
- Prevent duplicate attendance.
- Maintain attendance history.

### 6. Report Generation Module
- View daily attendance.
- Generate monthly attendance reports.
- Search records by student or employee ID.
- Export attendance data.

## Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Barcode-Scanning-Attendance-System.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Barcode-Scanning-Attendance-System
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

For Linux or macOS:

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Run the Application

For Streamlit:

```bash
streamlit run app.py
```

For Flask:

```bash
python app.py
```
