<p align="center"><img src="./.github/assets/header.svg" width="100%" alt="ANPR check-in and check-out. Reads number plates from a camera and logs when each vehicle arrives and leaves."/></p>

![overViewAllSystem](OverView.jpg)

## <img src="./.github/assets/icon-features.svg" width="30" align="top" alt=""/> What's New in v2?

The **v2 update** of the **Automated Number Plate Recognition (ANPR) System** brings major improvements in **accuracy, performance, and system architecture**.

### Key Differences Between v1 and v2

| Feature | **v1** | **v2** |
|---------|--------|--------|
| **License Plate Detection** | YOLOv4 | **Upgraded to YOLOv11** |
| **OCR (Text Extraction)** | Default PaddleOCR | **Optimized with OpenCV Pre-processing** |
| **Database Schema** | Basic user tracking | **Indexes, constraints & duration calculation** |
| **Vehicle Entry/Exit Logic** | Manual input handling | **Automated duplicate entry prevention** |
| **Web Application** | Basic frontend | **Real-time tracking with Express.js** |
| **Error Handling** | Limited | **Enhanced database error handling & logging** |
| **Environment Management** | Regular Python setup | **Anaconda virtual environment for better package management** |
| **Security Enhancements** | Basic MySQL setup | **.env file for database credentials protection** |

---

## <img src="./.github/assets/icon-overview.svg" width="30" align="top" alt=""/> Overview

This project implements an **Automated Number Plate Recognition (ANPR)** system to automate **vehicle check-in and check-out** using **deep learning and computer vision**. It captures license plate images, processes them to extract text, and **stores the data** for future reference. A web interface is available to track vehicle history.

---

## <img src="./.github/assets/icon-features.svg" width="30" align="top" alt=""/> Features

- **YOLOv11 for Improved License Plate Detection**  
- **Better OCR Accuracy with PaddleOCR & OpenCV**  
- **Optimized MySQL Database (Indexes, Constraints, Auto-calculated Duration)**  
- **Automated Vehicle Entry & Exit Management**  
- **Secure .env File for Database Credentials**  
- **Real-time Web Tracking with Express.js**  

---

## <img src="./.github/assets/icon-install.svg" width="30" align="top" alt=""/> Installation & Setup

### Prerequisites:
- **Anaconda** – [Download](https://www.anaconda.com/products/distribution)
- **MySQL** – [Download](https://dev.mysql.com/downloads/installer/)
- **Node.js & npm** – [Download](https://nodejs.org/)
- **VS Code** – [Download](https://code.visualstudio.com/)

---

### Step-by-Step Setup

#### 1. Clone the Repository
```sh
git clone https://github.com/Yousefa7medmaher/ANPR-System.git
cd ANPR-System
```

#### 2. Create a Conda Environment
```sh
conda create --name anpr_env python=3.9 -y
conda activate anpr_env
```

#### 3. Install Dependencies
```sh
pip install -r requirements.txt
```

#### 4. Set Up the Database

Run the following SQL commands in MySQL:

```sql
CREATE DATABASE CarEntryDB;
USE CarEntryDB;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    letters VARCHAR(10) NOT NULL,
    number VARCHAR(10) NOT NULL,
    CONSTRAINT unique_car UNIQUE (letters, number)
);

CREATE TABLE appointments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    entry_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    exit_time DATETIME DEFAULT NULL,
    duration INT GENERATED ALWAYS AS (TIMESTAMPDIFF(MINUTE, entry_time, exit_time)) STORED,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT unique_entry UNIQUE (user_id, exit_time)
);

CREATE INDEX idx_car ON users(letters, number);
```

#### 5. Run the Application
```sh
python main.py
```

---

 

## <img src="./.github/assets/icon-people.svg" width="30" align="top" alt=""/> Contributors
- **Yousef Ahmed Maher** (Team Lead)  
  [GitHub](https://github.com/Yousefa7medmaher) | [LinkedIn](https://www.linkedin.com/in/yousef-ahmed-maher-272275279)  
- **Hazem**  
- **Ahmed Alaa**  
- **Zyad**  
- **Malak**  
- **Ahd**  
- **Mena**  

---
 

## <img src="./.github/assets/icon-license.svg" width="30" align="top" alt=""/> License
This project is licensed under the **MIT License**.
