# Product Inventory Management System

A Product Inventory Management System built using Java 21, Spring Boot, Maven, Spring Data JPA, and MySQL. The application provides REST APIs for managing products, updating stock quantities, searching products, and monitoring inventory levels.

## Features

- Add a product
- View all products
- View a product by ID
- Update product details
- Delete a product
- Search products by name
- Filter products by category
- Find low-stock products
- Add stock to a product
- Remove stock with an insufficient-stock check
- Validate incoming request data
- Return basic error responses for invalid requests and missing products

## Technology stack

- Java 21
- Spring Boot 3.5.6
- Maven
- Spring Web
- Spring Data JPA
- Hibernate
- MySQL
- Jakarta Bean Validation
- Postman (for API testing)

## Project structure

```text
product-inventory-management/
├── database/
│   └── product_inventory.sql
├── src/
│   ├── main/
│   │   ├── java/com/college/inventory/
│   │   │   ├── controller/
│   │   │   ├── dto/
│   │   │   ├── entity/
│   │   │   ├── exception/
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   └── ProductInventoryApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── .gitignore
├── pom.xml
└── README.md
```

## Requirements

Install the following before running the project:

1. JDK 21
2. MySQL Server 8 or later
3. Maven 3.9+ (or use the Maven wrapper if you add one)
4. Postman (optional, for API testing)

Check Java and Maven:

```bash
java -version
mvn -version
```

## MySQL setup

Start your MySQL server and run:

```sql
CREATE DATABASE product_inventory;
```

The SQL script is available at `database/product_inventory.sql`.

Open `src/main/resources/application.properties` and configure your MySQL username and password.

For example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/product_inventory?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=your_mysql_password
```

Alternatively, set the `DB_PASSWORD` environment variable. The default configuration uses an empty password when `DB_PASSWORD` is not set.

**Do not commit real database credentials to GitHub.**

## Run the application

From the project root:

```bash
mvn clean install
mvn spring-boot:run
```

The API starts at:

```text
http://localhost:8080
```

Hibernate creates the `products` table automatically because `spring.jpa.hibernate.ddl-auto=update` is configured.

## API endpoints

Base URL: `http://localhost:8080/api/products`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/products` | Add a product |
| GET | `/api/products` | Get all products |
| GET | `/api/products/{id}` | Get a product by ID |
| PUT | `/api/products/{id}` | Update a product |
| DELETE | `/api/products/{id}` | Delete a product |
| GET | `/api/products/search?name=phone` | Search by product name |
| GET | `/api/products/category/{category}` | Filter by category |
| GET | `/api/products/low-stock?threshold=5` | Find products at or below a stock threshold |
| PATCH | `/api/products/{id}/stock/add` | Add stock |
| PATCH | `/api/products/{id}/stock/remove` | Remove stock |

## Example requests

### 1. Add a product

`POST /api/products`

```json
{
  "name": "Wireless Mouse",
  "description": "USB wireless mouse",
  "price": 599.00,
  "quantity": 20,
  "category": "Electronics"
}
```

### 2. Get all products

`GET /api/products`

### 3. Update a product

`PUT /api/products/1`

```json
{
  "name": "Wireless Mouse",
  "description": "Updated wireless mouse",
  "price": 649.00,
  "quantity": 18,
  "category": "Electronics"
}
```

### 4. Add stock

`PATCH /api/products/1/stock/add`

```json
{
  "quantity": 10
}
```

### 5. Remove stock

`PATCH /api/products/1/stock/remove`

```json
{
  "quantity": 3
}
```

If the requested removal quantity is greater than the available stock, the API returns HTTP 400.

## Common HTTP status codes

- `200 OK` — request completed successfully
- `201 Created` — product created
- `204 No Content` — product deleted
- `400 Bad Request` — invalid input or insufficient stock
- `404 Not Found` — product ID does not exist

## Notes

- Product price uses `BigDecimal` rather than `double` to represent decimal currency values more reliably.
- Product quantity cannot be negative.
- The category is stored as a text field to keep the assignment straightforward.
- Stock changes are handled by dedicated endpoints.
- This is an educational REST API project. It does not include authentication, a frontend, supplier management, or a separate stock transaction history.

## Future improvements (optional)

- Add product categories as a separate database table.
- Add a stock transaction history.
- Add pagination and sorting.
- Add Swagger/OpenAPI documentation.
- Add unit and integration tests.

## Author

**Student Name:** [Taniya Patial]  
**Project:** Product Inventory Management System
