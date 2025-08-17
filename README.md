# Exam Generator

Automatic **manual & random** exam generator backed by **MySQL**, implemented with the **MVC** design pattern.  

---

## ✨ Features

- Build and manage a **question bank** (open-ended & multiple-choice).
- **Manual** exam generation (user selects questions).
- **Automatic** exam generation (random selection with rules).
- **Validation rules** to keep data consistent (see below).
- **JavaFX** UI for a desktop experience.
- **MySQL** persistence via JDBC (`Query` class).

> The original in-memory implementation lives in `Original project/`.  
> The DB-backed version redirects operations to MySQL via `Query`.

---

## 🧱 Architecture (MVC)

- **Model** — domain entities (Question, Answer, Exam) + data access.
- **View** — JavaFX UI (FXML/controls).
- **Controller** — orchestrates user actions, validation, and services.

---

## ✅ Validation Rules

- **No duplicate questions**: identical wording is not allowed *unless* the types differ (Open vs American).
- **American Questions**:
  - At least **4 unique** answer options.
  - Auto-add two options:
    - “**All answers are correct**”
    - “**None of the answers are correct**”

---

## 🛠 Tech Stack

- **Language:** Java  
- **UI:** JavaFX  
- **Database:** MySQL  
- **Persistence:** JDBC (MySQL Connector/J)  
- **Pattern:** MVC

---

## 📦 Prerequisites

- **JDK** 11+  
- **JavaFX SDK**  
- **MySQL Server** + **MySQL Workbench**  
- **MySQL Connector/J** (on classpath)

---

## 🗄️ Database Setup

This software works with a local MySql Data base, so to run the software independently one must first create the data base using MySql workbench with the the code in the "MySqlCode" folder.
Query class found in the folder "module" is the class with all related functions to the DB. The connection with DB is created in the function "createConnector" (you'll need to change the information there to your mysql local information).

Program flow with data base:

from the controller class in controller folder we are calling functions in the "operating system module" class ---->  "operating system module" functions related to the DB are calling the relevant functions in the Query class.



