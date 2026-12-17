# BatchHub – Batch Management System

BatchHub is a web-based Batch Management System developed using **Java, Spring Boot, and MongoDB**. It provides a simple and user-friendly interface to manage batch information, including Batch ID, Batch Name, and Batch Fees.

The application uses REST APIs to perform CRUD (Create, Read, Update, Delete) operations and integrates the frontend with the backend using JavaScript Fetch API.

## 🚀 Features

- **Add Batch:** Create new batch records with batch name and fees.
- **Display Batches:** Retrieve and display all available batches.
- **Search Batch:** Find a specific batch using its Batch ID.
- **Update Batch:** Modify existing batch information.
- **Delete Batch:** Remove a batch using its Batch ID.
- **MongoDB Integration:** Store and manage batch records using MongoDB.
- **User-Friendly Interface:** Simple interface with custom CSS styling.
- **Readable Server Responses:** Display API responses in a user-friendly format.
- **REST API Integration:** Communicate between frontend and backend using JavaScript Fetch API.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Backend programming |
| Spring Boot | Application development |
| Spring Data MongoDB | Database integration |
| MongoDB | Database |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |
| JavaScript | Frontend functionality |
| REST APIs | Client-server communication |
| Maven | Dependency and project management |

## 📸 Application Screenshots

### 1. Dashboard

![BatchHub Dashboard](screenshots/dashboard.png)

### 2. Add Batch

![Add Batch - Initial](screenshots/add-batch-1.png)

![Add Batch - Form](screenshots/add-batch-2.png)

![Add Batch - Response](screenshots/add-batch-3.png)

### 3. Display All Batches

![Display All Batches](screenshots/display-all-batches.png)

### 4. Search Batch

![Search Batch](screenshots/search-batch.png)

### 5. Update Batch

![Update Batch](screenshots/update-batch.png)

### 6. Delete Batch

![Delete Batch](screenshots/delete-batch.png)

### 7. Display Batches After Deletion

![Display Batches After Deletion](screenshots/display-batches-after-delete.png)

## 📂 Project Structure

```text
BatchHub/
│
├── .mvn/
│
├── screenshots/
│   ├── dashboard.png
│   ├── add-batch-1.png
│   ├── add-batch-2.png
│   ├── add-batch-3.png
│   ├── display-all-batches.png
│   ├── search-batch.png
│   ├── update-batch.png
│   ├── delete-batch.png
│   └── display-batches-after-delete.png
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── marvellous/
│   │   │           └── MarvellousFullStackPortal/
│   │   │               ├── controller/
│   │   │               │   ├── BatchEntryController.java
│   │   │               │   └── HealthCheck.java
│   │   │               │
│   │   │               ├── Entity/
│   │   │               │   └── BatchEntry.java
│   │   │               │
│   │   │               ├── Repository/
│   │   │               │   └── BatchEntryRepository.java
│   │   │               │
│   │   │               ├── service/
│   │   │               │   └── BatchEntryService.java
│   │   │               │
│   │   │               └── MarvellousFullStackPortalApplication.java
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       │   ├── index.html
│   │       │   └── style.css
│   │       │
│   │       ├── templates/
│   │       └── application.properties
│   │
│   └── test/
│
├── .gitattributes
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## ⚙️ How to Run the Project

### Prerequisites

Make sure the following are installed:

- Java JDK
- MongoDB
- Git (optional)

### Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/vrushali-s/BatchHub.git
```

**2. Navigate to the project directory**

```bash
cd BatchHub
```

**3. Configure MongoDB**

Update the MongoDB connection details in:

`src/main/resources/application.properties`

Make sure MongoDB is running before starting the application. Configure any database credentials through environment variables rather than committing secrets.

**4. Run the Spring Boot application**

For Windows:

```bash
mvnw.cmd spring-boot:run
```

For Linux/macOS:

```bash
./mvnw spring-boot:run
```

**5. Open the application**

Visit the following URL in your browser:

```text
http://localhost:8080
```

## 🔄 CRUD Operations

BatchHub supports the following operations:

| Operation | HTTP Method | Description |
|---|---|---|
| Create | POST | Add a new batch |
| Read All | GET | Retrieve all batches |
| Read Single | GET | Search batch by ID |
| Update | PUT | Update existing batch details |
| Delete | DELETE | Delete a batch by ID |

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Developing REST APIs using Spring Boot.
- Understanding layered architecture using Controller, Service, and Repository.
- Integrating MongoDB with Spring Data MongoDB.
- Implementing CRUD operations.
- Connecting frontend and backend using JavaScript Fetch API.
- Managing project dependencies using Maven.
- Building a simple web-based application.

## 👩‍💻 Author

**Vrushali Shinde**

- GitHub: [vrushali-s](https://github.com/vrushali-s)
- LinkedIn: [Vrushali Shinde](https://www.linkedin.com/in/vrushali-s-a33473237/)

---

⭐ If you find this project interesting, feel free to explore the repository!