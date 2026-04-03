# Java Spring Boot Simple CRUD

A simple CRUD application built with Spring Boot, Thymeleaf, and SQLite.

## Tech Stack

- Java 26
- Spring Boot 4.0.5
- Spring Data JPA
- SQLite
- Thymeleaf
- Tailwind CSS (CDN)

## Features

- Create, Read, Update, and Delete posts
- Homepage with a list of all posts
- View individual post details
- Edit existing posts

## Getting Started

```bash
./mvnw spring-boot:run
```

The app will be available at `http://localhost:8080`.

## Pages

| Route              | Description      |
| ------------------ | ---------------- |
| `/`                | List all posts   |
| `/create-post`     | Create a new post|
| `/view-post/{id}`  | View a post      |
| `/edit-post/{id}`  | Edit a post      |
