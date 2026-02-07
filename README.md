# Item Management REST API

This is a simple Java Spring Boot REST API application that allows users to
add items and retrieve items by ID.  
The application uses an in-memory data store (`ArrayList`) and is designed
for learning and demonstration purposes.

---

## Features

- Add a new item using REST API
- Get an item by ID
- Input validation for required fields
- In-memory data storage (no database)
- Simple and beginner-friendly structure

---

## Tech Stack

- Java (JDK 11 or above)
- Spring Boot
- Maven
- REST API

---

## Project Structure


---

## How to Run the Application Locally

1. Install **Java JDK 17**
2. Clone this repository
3. Open the project in **IntelliJ IDEA**
4. Run the main class:
   ItemapiApplication.java
5. The application will start on:

## USE POSTMAN ##

## API Endpoints

### 1. Add a New Item

- **Method:** POST
- **URL:** `http://localhost:8080/api/items`

**Request Body (JSON):**
```json
{
"id": 1,
"name": "Laptop",
"description": "Gaming laptop"
}
```
### 2. Get Item by ID

- **Method:** GET

- **URL:** `http://localhost:8080/api/items/1`

Description:

Fetches an item using its ID.







