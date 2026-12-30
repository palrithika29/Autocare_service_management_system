# Autocare_service_management_system
Here is the Management Information System I have created using Python and one of its Libraries, Thinkter for the Graphical User Interface (GUI).


# AutoCare Service Centre Management System

A Python-based desktop application designed to manage basic operations of an automobile service centre through a graphical user interface.

## About the Project

The AutoCare Service Centre Management System simplifies the process of entering customer and vehicle details, selecting vehicle services and generating service bills.

The application uses an Excel dataset to retrieve vehicle information and service-related costs, helping manage basic service-centre operations.

## Features

- **Customer Details:** Enter customer name and mobile number.
- **Vehicle Details:** Enter vehicle registration number.
- **Vehicle Selection:** Select vehicle make and corresponding model.
- **Service Selection:** Choose from available vehicle service types.
- **Spare Parts Cost:** Enter spare parts costs manually.
- **Input Validation:** Validate customer inputs, mobile numbers, vehicle registration numbers and spare parts costs.
- **Bill Calculation:** Calculate service costs and the final bill amount.
- **Job ID Generation:** Automatically generate a unique job ID.
- **Bill Generation:** Generate customer bills containing relevant service and vehicle details.
- **Bill Storage:** Save generated bills as text files in a local Bills folder.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application logic and processing |
| Tkinter | Graphical User Interface (GUI) |
| Pandas | Reading and processing Excel data |
| OpenPyXL | Excel file handling |
| Excel | Dataset storage |

## Dataset

The project uses an Excel dataset named `autocare_garage_dataset.xlsx`.

The dataset contains vehicle makes, models, service types and labour costs used by the application to retrieve relevant information and perform bill calculations.

The dataset is included in this repository.

## Project Structure

```text
AutoCare-Service-Centre-Management-System/
│
├── AUTOCARE_MIS.ipynb
├──  README.md
└──autocare_garage_dataset.xlsx

```

*Note: The Bills folder is generated locally by the application to store generated customer bills and is not included in this repository.*

## What I Learned

Through this project, I gained practical experience in:

- Developing a desktop GUI using Tkinter.
- Applying Python programming and OOP concepts.
- Working with Excel datasets using Pandas and OpenPyXL.
- Implementing input validation.
- Performing calculations using dataset values and user inputs.
- Generating unique job IDs.
- Creating and saving text-based bills.
- Applying programming concepts to a practical business scenario.

---

**Project Name:** AutoCare Service Centre Management System

**Programming Language:** Python

**Application Type:** Desktop GUI Application

**Project Domain:** Automobile Service Management

**Team Members:** 
-Rithika Pal.
-Anchal Yadav.
-Shourya Choubey.
-Janvi Vatari.
-Suhan Gaikwad.
