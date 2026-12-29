# First REST API in Spring

A simple REST API for managing products, built with Java and Spring Boot.
It was made as Exercise 16 (Task 2) at Vistula University.

Author: Azizbek Ildarov

## What it does

- Creates, reads, updates and deletes products
- Returns a clear 404 message when a product does not exist
- Stores the products in an H2 in-memory database
- Shows interactive API documentation in Swagger UI

## Technologies

- Java 17
- Spring Boot (Spring Web, Spring Data JPA, DevTools)
- H2 Database
- Swagger UI (springdoc-openapi)
- Maven

## How to run it

1. Open the project in IntelliJ IDEA and wait until Maven downloads the dependencies.
2. Run the class `FirstRestApiSpringApplication`.
3. The application starts at `http://localhost:8080`.

## Endpoints

| Method | Address | What it does | Success status |
|---|---|---|---|
| POST | `/api/v1/products` | Creates a product | 201 Created |
| GET | `/api/v1/products` | Returns all products | 200 OK |
| GET | `/api/v1/products/{id}` | Returns one product | 200 OK |
| PUT | `/api/v1/products/{id}` | Changes the name of a product | 200 OK |
| DELETE | `/api/v1/products/{id}` | Deletes a product | 204 No Content |

If there is no product with the given id, the last three return `404 Not Found`.

## Example

Request: `POST /api/v1/products`

```json
{
  "name": "First product"
}
```

Response: `201 Created`

```json
{
  "id": 1,
  "name": "First product"
}
```

Response when product 99 does not exist: `404 Not Found`

```json
{
  "message": "Product with 99 not found"
}
```

## Useful pages

These work while the application is running:

- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- API documentation in JSON: `http://localhost:8080/v3/api-docs`
- H2 database console: `http://localhost:8080/console`
  - JDBC URL: `jdbc:h2:mem:testdb`
  - User name: `sa`
  - Password: leave empty

The database is kept in memory, so the products are removed when the application stops.

## Project structure

| Package | What is inside |
|---|---|
| `product.api` | Controller, plus the request and response classes |
| `product.service` | Business logic |
| `product.repository` | Access to the database |
| `product.domain` | The `Product` entity |
| `product.support` | Mapper and exception handling |
| `shared.api.response` | Error message sent to the client |
