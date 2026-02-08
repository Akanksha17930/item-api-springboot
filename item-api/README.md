# Item Management REST API

## Description
A simple Spring Boot REST API for managing items using in-memory storage.

## Technologies Used
- Java
- Spring Boot
- Maven

## How to Run
1. Clone the project
2. Run `mvn spring-boot:run`
3. App runs on `http://localhost:8080`

## API Endpoints

### Add Item
POST /api/items

Request Body:
{
  "name": "Item Name",
  "description": "Item Description"
}

### Get Item by ID
GET /api/items/{id}

## Notes
- Data is stored in memory using ArrayList
- No database is used
-# Item API

A simple Spring Boot REST API to manage items using in-memory storage.

## Features
- Add item
- Get item by ID
- Get all items
- Input validation

## Tech Stack
- Java 17
- Spring Boot
- Maven

## Run Instructions
1. Import project in Eclipse
2. Update Maven project
3. Run ItemApiApplication
4. Server runs on port 8080

## API Endpoints

### POST /api/items
```json
{
  "name": "Laptop",
  "description": "Dell i7"
}