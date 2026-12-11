# ESP32-Based RFID Smart Library Management System

An IoT-based Smart Library Management System that automates library operations using RFID technology, ESP32, Firebase Realtime Database, and a React-based web application.

## Overview

The **Smart Library Management System** is an individual IoT project developed to simplify and automate library management processes.

The system uses RFID technology to identify library users and books, while an ESP32 microcontroller handles hardware-level operations and communicates with Firebase Realtime Database for cloud-based data management.

A React-based web application provides an interface for managing library information, monitoring borrowing activities, and accessing stored records.

The project integrates embedded systems, wireless communication, cloud database management, and web development into a unified solution.

## Key Features

- **RFID-Based Identification** – Identifies library users and books through RFID technology.
- **Automated Record Management** – Handles user, book, borrowing, and return records.
- **ESP32 Integration** – Uses ESP32 for hardware-level control and communication.
- **Cloud Database Integration** – Stores and retrieves library information using Firebase Realtime Database.
- **Web-Based Management Interface** – Provides a React application for managing library operations.
- **Real-Time Data Communication** – Connects the embedded hardware with the cloud database.
- **Centralized Data Management** – Maintains library records in a centralized database.

## System Architecture

The system consists of three main components:

1. **Hardware Layer**
   - ESP32 microcontroller
   - RFID reader
   - RFID tags/cards

2. **Cloud Layer**
   - Firebase Realtime Database
   - User information
   - Book information
   - Borrowing and return records

3. **Application Layer**
   - React-based web application
   - Library record management
   - User and book management
   - Borrowing and return monitoring

### Architecture Overview

```text
       RFID Cards / Tags
               |
               v
        RFID Reader
               |
               v
             ESP32
               |
               v
       Firebase Realtime
           Database
               |
               v
        React Web App
               |
               v
       Library Management
```

## Technologies Used

| Category | Technologies |
|---|---|
| Microcontroller | ESP32 |
| Identification | RFID |
| Database | Firebase Realtime Database |
| Frontend | React.js |
| Programming | C/C++, JavaScript |
| Communication | Wi-Fi |
| Development | Arduino IDE / Web Development Tools |

## Project Structure

The repository contains the embedded firmware, web application, and associated project resources.

```text
Smart-Library-Management-System/
│
├── firmware/
│   └── ESP32 source code
│
├── web-app/
│   └── React application
│
├── documentation/
│   └── Project documentation
│
└── README.md
```

*The directory structure may be adjusted to match the actual repository.*

## Getting Started

### Prerequisites

- ESP32 development board
- Compatible RFID reader and RFID cards/tags
- Arduino IDE or compatible ESP32 development environment
- Node.js and npm
- Firebase project

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Smart-Library-Management-System
```

### 2. Configure Firebase

1. Create a Firebase project.
2. Enable Firebase Realtime Database.
3. Configure the database connection.
4. Add the required Firebase configuration to the application and ESP32 firmware.
5. Configure appropriate database security rules.

**Important:** Do not commit private credentials, API secrets, or sensitive configuration files to GitHub.

### 3. Configure ESP32

1. Open the firmware in your ESP32 development environment.
2. Install the required libraries.
3. Configure Wi-Fi credentials.
4. Configure Firebase connection details.
5. Connect the RFID reader to the ESP32 according to the hardware configuration.
6. Upload the firmware to the ESP32.

### 4. Run the Web Application

Navigate to the web application directory:

```bash
cd web-app
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal.

## Applications

- Automated library management
- RFID-based user and book identification
- Digital borrowing and return tracking
- Centralized library record management
- IoT-based information management systems

## Project Information

| Detail | Description |
|---|---|
| Project | ESP32-Based RFID Smart Library Management System |
| Year | 2026 |
| Project Type | Individual Project |
| Domain | Embedded Systems / IoT |
| Status | Implemented; undergoing refinement |

<img width="1900" height="625" alt="image" src="https://github.com/user-attachments/assets/6cd28793-e372-4577-881d-123c2780ea91" />
<img width="710" height="501" alt="image" src="https://github.com/user-attachments/assets/27555c96-5333-4a05-9716-63590d48af4d" />
<img width="817" height="502" alt="image" src="https://github.com/user-attachments/assets/3672c77f-4939-419c-86c5-95b95bde818d" />



## Future Improvements

- Enhanced user registration and validation.
- Improved RFID-based transaction handling.
- Additional access control and authentication mechanisms.
- Improved error handling and communication reliability.
- Enhanced dashboard analytics and reporting.

## Author

**Sevan Fernando**

BSc (Hons) in Engineering – Telecommunication  
Faculty of Engineering, University of Sri Jayewardenepura

- GitHub: [@sevantharushika](https://github.com/sevantharushika)
- LinkedIn: [Sevan Fernando](https://www.linkedin.com/in/sevan-fernando-6985a9358/)

---

*Developed as an individual project exploring the integration of embedded systems, RFID technology, cloud computing, and web-based application development.*
