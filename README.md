# SKILL - 6: Spring MVC Web Request Handling Demo

## 📌 Objective

To implement a Spring Boot MVC application demonstrating different types of web request handling using annotations like:

* `@RestController`
* `@GetMapping`
* `@PostMapping`
* `@PathVariable`
* `@RequestParam`

---

## 🧰 Technologies Used

* Java 21
* Spring Boot
* Spring Web MVC
* Maven
* REST API

---

## 📂 Project Structure

```
src/
 ├── main/
 │   ├── java/com/spring/mvc/
 │   │   ├── controller/LibraryController.java
 │   │   ├── model/Book.java
 │   │   └── SpringMvcSkill6Application.java
 │   └── resources/application.properties
```

---

## ⚙️ Features Implemented

1. `/welcome` → Returns welcome message
2. `/count` → Returns total number of books
3. `/price` → Returns sample book price
4. `/books` → Returns list of books
5. `/books/{id}` → Returns book by ID (PathVariable)
6. `/search?title=Java` → Search using RequestParam
7. `/author/{name}` → Returns author name
8. `/addbook` (POST) → Adds new book
9. `/viewbooks` → Displays all books

---

## ▶️ How to Run

1. Run `SpringMvcSkill6Application.java`
2. Open browser:

```
http://localhost:8080/welcome
```

---

## 📌 Sample API Endpoints

* http://localhost:8080/welcome
* http://localhost:8080/count
* http://localhost:8080/books
* http://localhost:8080/books/1
* http://localhost:8080/search?title=Java

---

## ✅ Output

* REST APIs return JSON / text responses
* Successfully handles GET and POST requests

---

## 🎯 Conclusion

This project demonstrates how Spring MVC handles different types of HTTP requests using annotations and RESTful services.
