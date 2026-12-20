<div align="center">

# 🗄️ DataGenerator

### SQL Test Data Generator | C++ & Qt

**A desktop application for generating structured SQL test data from relational database schemas.**

![C++11](https://img.shields.io/badge/C%2B%2B-11-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Qt 5](https://img.shields.io/badge/Qt-5-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Oracle SQL](https://img.shields.io/badge/Oracle-SQL-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

[✨ Features](#-features) • [⚙️ How It Works](#️-how-it-works) • [🚀 Getting Started](#-getting-started) • [🏗️ Architecture](#️-architecture) • [📈 Roadmap](#-roadmap)

</div>

---

## 📖 Overview

**DataGenerator** is a C++/Qt desktop application designed to simplify the creation of test datasets for relational databases.

Instead of manually writing hundreds of SQL `INSERT` statements, DataGenerator analyzes an existing SQL schema, identifies its tables and columns, and generates sample data while taking relational dependencies into account.

The application provides a graphical interface for configuring generation rules, managing reusable data lists and exporting SQL scripts compatible with **Oracle** and **MySQL**.

> 💡 **Project background**  
> Originally developed as a computer science school project, DataGenerator demonstrates practical skills in C++ programming, Qt desktop development, object-oriented design, SQL parsing and relational data modelling.

---

## ✨ Features

### 🔍 SQL Schema Analysis

- 📂 Import SQL schema files (`.sql`).
- 🗃️ Identify tables and their columns.
- 🧩 Build an internal object-oriented representation of the database.
- 🖥️ Explore the detected structure through a Qt graphical interface.
- 📥 Select files through a dialog or drag-and-drop interaction.

### 🔗 Relationship-Aware Generation

- 🔑 **Primary keys:** Generate sequential identifiers.
- 🔗 **Foreign keys:** Generate references within the range of available records.
- 🧠 **Dependency management:** Process tables according to their dependency levels.
- 🔄 **Duplicate handling:** Detect and regenerate certain duplicate foreign-key combinations.
- 📊 **Configurable volume:** Define how many records should be generated.

### 🎲 Customizable Data Generation

| Generation mode | Description |
|---|---|
| 🔑 Primary key | Sequential numeric identifiers |
| 🔗 Foreign key | References to generated records |
| 🎲 Random value | Random selection from a predefined list |
| 📋 Custom list | Values from user-managed data files |
| ⭕ Null value | Empty or null values |

### 📝 Custom Data Lists

- ➕ Create new lists.
- ✏️ Edit existing lists.
- 🗑️ Delete unused lists.
- 📋 Assign lists to database columns.
- 💾 Reuse stored values across generation sessions.

These lists make it possible to generate meaningful sample datasets using predefined names, locations, categories or other domain-specific values.

### 💾 SQL Script Export

Generated records can be exported as SQL `INSERT` statements:

- **Oracle SQL:** Database-specific date conversion using `TO_DATE`.
- **MySQL:** SQL statements with appropriately formatted date values.

The export process also distinguishes numerical values from quoted text fields.

---

## 🖥️ Screenshots

📸 [Browse application screenshots](https://github.com/M-Sabia/DataGenerator/tree/master/screenshots)

![DataGenerator - screenshot](screenshots/data_generator.png)

The interface covers SQL schema selection, table and column inspection, generation configuration, foreign-key selection, custom list management and SQL export.

---

## ⚙️ How It Works

### 1️⃣ Import a SQL Schema

Open an existing SQL file containing table definitions. The parser creates an internal representation of the detected database structure.

### 2️⃣ Configure Generation Rules

Select the tables and configure the generation strategy for each column: sequential identifiers, foreign-key references, random values or reusable data lists.

### 3️⃣ Resolve Table Dependencies

DataGenerator determines a processing order for the tables so that referenced tables can be handled before dependent tables.

### 4️⃣ Generate Test Records

Choose the number of rows to generate. The application creates values according to the configured rules and checks certain duplicate combinations.

### 5️⃣ Export the SQL Script

Select Oracle or MySQL and export the generated `INSERT` statements for review and execution in a test database.

---

## 🏗️ Architecture

The application uses an object-oriented design with distinct components for database modelling, SQL parsing, data generation and graphical interaction.

### 🧩 Core Components

| Component | Responsibility |
|---|---|
| `MainWindow` | Main graphical interface and generation workflow |
| `Parseur` | SQL schema parsing and structural analysis |
| `Table` | Table representation and dependency management |
| `Champ` | Column properties and generation configuration |
| `Element` | Individual generated values |
| `Aleatoire` | Random selection from predefined data lists |
| `DialogPivot` | Foreign-key relationship configuration |
| `EditListDialog` | Creation and modification of custom lists |
| `ChoiceListDialog` | Selection of existing data lists |

### 📁 Project Structure

| File / Directory | Description |
|---|---|
| `DataGenerator.pro` | Qt qmake project configuration |
| `main.cpp` | Application entry point |
| `mainwindow.*` | Main interface and generation logic |
| `parseur.*` | SQL parsing implementation |
| `table.*` | Table model |
| `champ.*` | Column model |
| `element.*` | Generated-value model |
| `aleatoire.*` | Random data selection |
| `dialogpivot.*` | Relationship configuration |
| `editlistdialog.*` | Custom list editor |
| `choicelistdialog.*` | List selection dialog |
| `Data/` | Example SQL and application data |
| `Liste/` | Reusable value lists |
| `screenshots/` | Application screenshots |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| 💻 **C++11** | Application logic and object-oriented design |
| 🟢 **Qt 5 / Qt Widgets** | Desktop graphical interface |
| 🎨 **Qt Designer** | Interface design |
| ⚙️ **qmake** | Build configuration |
| 🗄️ **SQL** | Schema analysis and statement generation |
| 🔴 **Oracle** | Oracle-compatible SQL export |
| 🐬 **MySQL** | MySQL-compatible SQL export |

**Development tools:** Qt Creator, Git and GitHub.

---

## 🚀 Getting Started

### 📋 Prerequisites

- Qt 5
- Qt Creator
- A compatible C++ compiler
- qmake

### 📥 Installation

**1. Clone the repository:**

```bash
git clone https://github.com/M-Sabia/DataGenerator.git
cd DataGenerator
```

**2. Open the project:** Open `DataGenerator.pro` in Qt Creator.

**3. Configure the build:** Select a compatible Qt 5 development kit.

**4. Build and run:** Use Qt Creator to compile and launch the application.

> ⚠️ **Important:** Keep the `Liste` directory accessible from the application's working directory so predefined data lists can be loaded.

---

## 📚 Usage

1. 📂 **Load** an SQL schema.
2. 🔍 **Inspect** the detected tables and columns.
3. ⚙️ **Configure** the generation strategy for each field.
4. 🔗 **Associate** foreign keys with referenced tables.
5. 🔢 **Choose** the number of records.
6. 🎲 **Generate** the sample dataset.
7. 💾 **Export** the SQL script.
8. 🗄️ **Execute** the script in your test environment.

---

## 🎯 Use Cases

| Use case | Benefit |
|---|---|
| 🧪 Database testing | Populate development databases with sample records |
| 🎓 Education | Explore relational schemas and SQL relationships |
| 🛠️ Application development | Create datasets for application testing |
| 📊 Demonstrations | Prepare populated databases for demonstrations |
| 🔍 SQL experimentation | Generate records for query testing |
| 🗃️ Database prototyping | Populate new relational structures |

---

## 💡 Skills Demonstrated

### 💻 C++ Development

- Object-oriented programming and class design
- Dynamic memory management
- Data structures and collections
- File handling and text processing

### 🟢 Qt Development

- Desktop application architecture
- Qt Widgets and Qt Designer
- Signals and slots
- Dialog management and event handling

### 🗄️ Database Engineering

- Relational database modelling
- Primary-key and foreign-key relationships
- SQL schema interpretation
- Dependency-aware data generation
- Database-specific SQL formatting

### 🧩 Problem Solving

- Transforming database structures into C++ objects
- Handling dependencies between relational entities
- Generating coherent datasets
- Designing a configurable desktop workflow

---

## 👨‍💻 Author

**Miguel Sabia**  
[GitHub Profile](https://github.com/M-Sabia)

This project is part of my software development portfolio and showcases my experience with C++, Qt, object-oriented programming and relational database processing.
