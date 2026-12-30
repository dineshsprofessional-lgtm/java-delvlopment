# E-Commerce Backend — Capstone Deliverable

## 1. Executive Summary & Scope
A production-style, multi-tiered **E-Commerce Backend API** built with Java 21, Spring Boot 3, Spring Data JPA, Spring Security (JWT), PostgreSQL, Flyway migrations, and OpenAPI 3 / Swagger UI.

### Core Capabilities
- User registration, login, and role-based access control (`CUSTOMER`, `ADMIN`).
- Catalog management (categories, products, SKU stock tracking, pagination/filtering).
- Transactional order placement with stock validation and order status lifecycle.
- OpenAPI/Swagger documentation, architecture & ER documentation, GitHub workflow, and demo script.

---

## 2. Multi-Tiered Architecture

```text
Client / Swagger UI / Postman
          │
          ▼
┌─────────────────────┐
│   Controller Layer  │  REST endpoints, validation (@Valid), HTTP mapping
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│    Service Layer    │  Business rules, @Transactional boundaries, mapping
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│  Repository Layer   │  Spring Data JPA interfaces & custom queries
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│ PostgreSQL + Flyway │  Normalized tables, foreign keys, versioned DDL
└─────────────────────┘
```

### Package Layout
```text
ecommerce-backend/
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DATABASE_SCHEMA.md
│   └── DEMO_WALKTHROUGH.md
├── src/main/java/com/capstone/ecommerce/
│   ├── EcommerceBackendApplication.java
│   ├── config/
│   │   ├── OpenApiConfig.java
│   │   └── SecurityConfig.java
│   ├── controller/
│   │   ├── AuthController.java
│   │   ├── ProductController.java
│   │   └── OrderController.java
│   ├── dto/
│   │   ├── AuthRequest.java
│   │   ├── AuthResponse.java
│   │   ├── ProductRequest.java
│   │   ├── ProductResponse.java
│   │   ├── OrderItemRequest.java
│   │   ├── OrderRequest.java
│   │   └── OrderResponse.java
│   ├── entity/
│   │   ├── User.java
│   │   ├── Category.java
│   │   ├── Product.java
│   │   ├── Order.java
│   │   └── OrderItem.java
│   ├── exception/
│   │   ├── GlobalExceptionHandler.java
│   │   ├── ResourceNotFoundException.java
│   │   └── InsufficientStockException.java
│   ├── repository/
│   │   ├── UserRepository.java
│   │   ├── CategoryRepository.java
│   │   ├── ProductRepository.java
│   │   └── OrderRepository.java
│   ├── security/
│   │   └── JwtService.java
│   └── service/
│       ├── AuthService.java
│       ├── ProductService.java
│       └── OrderService.java
├── src/main/resources/
│   ├── application.yml
│   └── db/migration/
│       └── V1__init_schema.sql
├── compose.yaml
├── pom.xml
└── README.md
```

---

## 3. Database Schema & Relations (`V1__init_schema.sql`)

### Entity Relationships
- `users (1) ────< (N) orders`
- `categories (1) ────< (N) products`
- `orders (1) ────< (N) order_items`
- `products (1) ────< (N) order_items`

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    full_name VARCHAR(120) NOT NULL,
    email VARCHAR(160) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'CUSTOMER',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE categories (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    description VARCHAR(255)
);

CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    category_id BIGINT NOT NULL REFERENCES categories(id),
    sku VARCHAR(64) NOT NULL UNIQUE,
    name VARCHAR(160) NOT NULL,
    price NUMERIC(12, 2) NOT NULL CHECK (price >= 0),
    stock_quantity INT NOT NULL CHECK (stock_quantity >= 0),
    version BIGINT NOT NULL DEFAULT 0,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id),
    status VARCHAR(30) NOT NULL DEFAULT 'PENDING',
    total_amount NUMERIC(12, 2) NOT NULL CHECK (total_amount >= 0),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
    id BIGSERIAL PRIMARY KEY,
    order_id BIGINT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id BIGINT NOT NULL REFERENCES products(id),
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(12, 2) NOT NULL CHECK (unit_price >= 0)
);

CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_order_items_order ON order_items(order_id);
```

---

## 4. Build Configuration & Application Code

### `pom.xml`
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.capstone</groupId>
    <artifactId>ecommerce-backend</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.1</version>
    </parent>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-core</artifactId>
        </dependency>
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-database-postgresql</artifactId>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>2.7.0</version>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-api</artifactId>
            <version>0.12.6</version>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-impl</artifactId>
            <version>0.12.6</version>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-jackson</artifactId>
            <version>0.12.6</version>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

### `compose.yaml`
```yaml
services:
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB: ecommerce
      POSTGRES_USER: app_user
      POSTGRES_PASSWORD: app_password
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

### `src/main/resources/application.yml`
```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5432/ecommerce}
    username: ${DB_USER:app_user}
    password: ${DB_PASSWORD:app_password}
  jpa:
    hibernate:
      ddl-auto: validate
    open-in-view: false
  flyway:
    enabled: true
    locations: classpath:db/migration

app:
  jwt:
    secret: ${JWT_SECRET:change-me-in-production-min-32-chars-secret}
    expiration-ms: 86400000

springdoc:
  swagger-ui:
    path: /swagger-ui.html
```

### Key Java Classes
```java
package com.capstone.ecommerce;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class EcommerceBackendApplication {
    public static void main(String[] args) {
        SpringApplication.run(EcommerceBackendApplication.class, args);
    }
}
```

```java
package com.capstone.ecommerce.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    @Column(nullable = false, length = 30)
    private String status = "PENDING";

    @Column(name = "total_amount", nullable = false, precision = 12, scale = 2)
    private BigDecimal totalAmount = BigDecimal.ZERO;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt = Instant.now();

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    public void addItem(OrderItem item) {
        item.setOrder(this);
        items.add(item);
    }

    public Long getId() { return id; }
    public User getUser() { return user; }
    public void setUser(User user) { this.user = user; }
    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }
    public BigDecimal getTotalAmount() { return totalAmount; }
    public void setTotalAmount(BigDecimal totalAmount) { this.totalAmount = totalAmount; }
    public Instant getCreatedAt() { return createdAt; }
    public List<OrderItem> getItems() { return items; }
}
```

```java
package com.capstone.ecommerce.service;

import com.capstone.ecommerce.dto.OrderItemRequest;
import com.capstone.ecommerce.dto.OrderRequest;
import com.capstone.ecommerce.dto.OrderResponse;
import com.capstone.ecommerce.entity.*;
import com.capstone.ecommerce.exception.InsufficientStockException;
import com.capstone.ecommerce.exception.ResourceNotFoundException;
import com.capstone.ecommerce.repository.*;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;

@Service
public class OrderService {
    private final OrderRepository orderRepository;
    private final ProductRepository productRepository;
    private final UserRepository userRepository;

    public OrderService(OrderRepository orderRepository,
                        ProductRepository productRepository,
                        UserRepository userRepository) {
        this.orderRepository = orderRepository;
        this.productRepository = productRepository;
        this.userRepository = userRepository;
    }

    @Transactional
    public OrderResponse createOrder(Long userId, OrderRequest request) {
        User user = userRepository.findById(userId)
            .orElseThrow(() -> new ResourceNotFoundException("User not found: " + userId));

        Order order = new Order();
        order.setUser(user);
        order.setStatus("CONFIRMED");

        BigDecimal total = BigDecimal.ZERO;
        for (OrderItemRequest reqItem : request.items()) {
            Product product = productRepository.findById(reqItem.productId())
                .orElseThrow(() -> new ResourceNotFoundException("Product not found: " + reqItem.productId()));

            if (product.getStockQuantity() < reqItem.quantity()) {
                throw new InsufficientStockException("Insufficient stock for SKU " + product.getSku());
            }

            product.setStockQuantity(product.getStockQuantity() - reqItem.quantity());

            OrderItem item = new OrderItem();
            item.setProduct(product);
            item.setQuantity(reqItem.quantity());
            item.setUnitPrice(product.getPrice());
            order.addItem(item);

            total = total.add(product.getPrice().multiply(BigDecimal.valueOf(reqItem.quantity())));
        }

        order.setTotalAmount(total);
        Order saved = orderRepository.save(order);
        return OrderResponse.from(saved);
    }
}
```

---

## 5. API Documentation (REST Contract)

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Register a new customer account |
| `POST` | `/api/auth/login` | Public | Authenticate and obtain JWT bearer token |
| `GET` | `/api/products` | Public | Paginated product catalog (`page`, `size`, `categoryId`) |
| `POST` | `/api/products` | `ADMIN` | Create a product with SKU and initial stock |
| `POST` | `/api/orders` | `CUSTOMER` | Atomically reserve stock and create an order |
| `GET` | `/api/orders/{id}` | Owner/`ADMIN` | Fetch order details and line items |
| `GET` | `/swagger-ui.html` | Public | Interactive OpenAPI 3 documentation |

---

## 6. Build, Run & Verification Commands

```bash
# 1. Start PostgreSQL
docker compose up -d

# 2. Run unit/integration tests & package JAR
./mvnw clean verify

# 3. Start Spring Boot API
./mvnw spring-boot:run
```

---

## 7. GitHub Repository & Walkthrough Demo Checklist

### GitHub Setup
```bash
git init
git add .
git commit -m "feat: implement multi-tiered Spring Boot e-commerce backend"
git branch -M main
git remote add origin https://github.com/<your-username>/ecommerce-backend.git
git push -u origin main
```

### Demo Video Script (3–5 Minutes)
1. **Architecture & Schema (45s):** Show `docs/ARCHITECTURE.md`, `V1__init_schema.sql`, and running PostgreSQL container.
2. **Auth & Swagger UI (45s):** Register/login via `/api/auth/login`, paste JWT into Swagger Authorize modal.
3. **Catalog & Order Flow (90s):** Create product (`ADMIN`), list products, submit `/api/orders`, show stock decrement in DB.
4. **Error Handling & Tests (45s):** Trigger insufficient-stock `409`/`400` response and run `./mvnw test`.

### Post-Completion Step
Once your GitHub repository link and demo video are submitted and verified, open the **Certificate** tab in your course portal to claim your completion certificate and Letter of Recommendation.