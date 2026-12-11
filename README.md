# E-Commerce Web Application (Spring Boot + JSP + Hibernate)

A server-rendered Java e-commerce web application built with **Spring Boot 2.6.4**, **Spring MVC**, **Spring Security**, **Hibernate ORM**, and **JSP/JSTL**, backed by **MySQL**. It follows a layered MVC architecture (`controller` -> `services` -> `dao` -> `models`) with separate security filter chains for customer and admin workflows.

## Features

- **Role-Based Authentication & Security**
  - Dual Spring Security filter chains separating customer (`/**`) and admin (`/admin/**`) routes.
  - BCrypt password hashing (`BCryptPasswordEncoder`) with automatic migration of legacy plain-text passwords on user lookup.
  - Custom `403` access-denied handling (`403.jsp`).
- **Customer Workflows**
  - User registration (`ROLE_NORMAL`), login, and logout.
  - Browse available products on the home page (`/`) and catalog page (`/user/products`).
  - View and update user profile details (`/profileDisplay`, `/updateuser`).
- **Admin Workflows**
  - Dedicated admin login (`/admin/login`) and dashboard (`/admin/`, `/admin/Dashboard`).
  - Full category management: view, create, update, and delete categories.
  - Full product management: view, create, update, and delete products with category association, price, weight, quantity, image URL, and description.
  - View registered customer accounts (`/admin/customers`) and update admin profile.
- **Persistence & Data Model**
  - Custom Hibernate `LocalSessionFactoryBean` and `HibernateTransactionManager` configuration (with `HibernateJpaAutoConfiguration` excluded).
  - Entity models for `User` (`CUSTOMER`), `Category` (`CATEGORY`), `Product` (`PRODUCT`), `Cart` (`CART`), and `CartProduct` (`CART_PRODUCT` using composite key `CartProductId`).
  - Sample SQL seed script (`basedata.sql`) for initial categories, users, and products.

## Tech Stack

- **Language:** Java 11
- **Framework:** Spring Boot 2.6.4 (`spring-boot-starter-web`, `spring-boot-starter-security`, `spring-boot-starter-data-jpa`, `spring-boot-devtools`)
- **ORM:** Hibernate 5 (configured via `LocalSessionFactoryBean` in `HibernateConfiguration`)
- **Views:** JSP, JSTL, embedded Tomcat Jasper (`tomcat-embed-jasper`)
- **Database:** MySQL 8 (`mysql-connector-java` 8.0.33)
- **Testing:** JUnit 5 (`junit-jupiter` 5.10.0), `spring-boot-starter-test`
- **Build Tool:** Maven (with Maven Wrapper `mvnw` / `mvnw.cmd`)

## Project Structure

```text
java_pp/
├── src/
│   ├── main/
│   │   ├── java/com/jtspringproject/JtSpringProject/
│   │   │   ├── configuration/
│   │   │   │   ├── PasswordEncoderConfig.java       # BCryptPasswordEncoder bean
│   │   │   │   └── SecurityConfiguration.java       # Admin & User SecurityFilterChains + UserDetailsService
│   │   │   ├── controller/
│   │   │   │   ├── AdminController.java             # Admin dashboard, categories, products, customers, profile
│   │   │   │   ├── ErrorController.java             # /403 access denied handler
│   │   │   │   └── UserController.java              # Auth, home, product browsing, customer profile
│   │   │   ├── dao/
│   │   │   │   ├── cartDao.java
│   │   │   │   ├── cartProductDao.java
│   │   │   │   ├── categoryDao.java
│   │   │   │   ├── productDao.java
│   │   │   │   └── userDao.java
│   │   │   ├── models/
│   │   │   │   ├── Cart.java
│   │   │   │   ├── CartProduct.java
│   │   │   │   ├── CartProductId.java               # @Embeddable composite key
│   │   │   │   ├── Category.java
│   │   │   │   ├── Product.java
│   │   │   │   └── User.java                        # Mapped to CUSTOMER table
│   │   │   ├── services/
│   │   │   │   ├── cartService.java
│   │   │   │   ├── categoryService.java
│   │   │   │   ├── productService.java
│   │   │   │   └── userService.java
│   │   │   ├── HibernateConfiguration.java          # DataSource, SessionFactory, HibernateTransactionManager
│   │   │   └── JtSpringProjectApplication.java      # Entry point (excludes HibernateJpaAutoConfiguration)
│   │   ├── resources/
│   │   │   ├── Product Images/
│   │   │   └── application.properties               # Server, JSP view resolver, Hibernate & MySQL config
│   │   └── webapp/views/                            # JSP views (index, userLogin, register, adminHome, etc.)
│   └── test/
│       └── java/com/jtspringproject/JtSpringProject/
│           ├── models/
│           │   ├── CartProductIdTest.java
│           │   └── CartProductTest.java
│           └── JtSpringProjectApplicationTests.java
├── basedata.sql                                     # Schema & sample seed data for ecommjava DB
├── jenkins file                                     # Jenkins declarative CI/CD pipeline
├── mvnw / mvnw.cmd                                  # Maven Wrapper scripts
├── pom.xml                                          # Maven dependencies and build configuration
└── roadmap.md                                       # Project modernization & feature roadmap
```

## Getting Started

### Prerequisites

- **Java:** JDK 11+
- **Database:** MySQL 8.x (or MariaDB)
- **Build Tool:** Maven 3.8+ (optional if using the included `./mvnw` / `mvnw.cmd` wrapper)

### 1. Configure Database Properties

Edit `src/main/resources/application.properties` with your MySQL credentials:

```properties
server.port=8080
spring.mvc.view.prefix=/views/
spring.mvc.view.suffix=.jsp

hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
hibernate.show_sql=true
hibernate.hbm2ddl.auto=update

db.driver=com.mysql.cj.jdbc.Driver
db.url=jdbc:mysql://localhost:3306/ecommjava?createDatabaseIfNotExist=true
db.username=root
db.password=your_mysql_password
entitymanager.packagesToScan=com
```

### 2. Optional: Seed Sample Data

Run `basedata.sql` in MySQL to initialize the `ecommjava` database with sample categories, products, and development users:

```bash
mysql -u root -p < basedata.sql
```

Default development accounts in `basedata.sql`:

| Role | Username | Email | Password |
| :--- | :--- | :--- | :--- |
| `ROLE_ADMIN` | `admin` | `admin@nyan.cat` | `123` |
| `ROLE_NORMAL` | `lisa` | `lisa@gmail.com` | `765` |

> **Note:** Seeded passwords in `basedata.sql` are plain-text for local setup only; `userService` automatically encodes them with BCrypt the first time the user is loaded.

### 3. Build and Run

Using the Maven Wrapper (Linux/macOS):

```bash
./mvnw clean package
./mvnw spring-boot:run
```

On Windows PowerShell / CMD:

```powershell
.\mvnw.cmd clean package
.\mvnw.cmd spring-boot:run
```

Once started, open:
- **Customer Portal:** `http://localhost:8080/`
- **Admin Login:** `http://localhost:8080/admin/login`

### IDE Note (IntelliJ IDEA)

If JSP views return `404` when running from IntelliJ IDEA, set the Run Configuration **Working Directory** to `$MODULE_WORKING_DIR$` so `src/main/webapp/views/` is resolved properly.

## Routes & Endpoints

### Public & Customer Routes (`UserController`, `ErrorController`)

| Method | Path | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/login` | Public | Customer login page (`userLogin.jsp`) |
| `POST` | `/userloginvalidate` | Public | Spring Security login processing URL |
| `GET` | `/register` | Public | Customer registration page (`register.jsp`) |
| `POST` | `/newuserregister` | Public | Registers a new customer with `ROLE_NORMAL` |
| `GET` | `/` | `ROLE_USER` | Customer home page with product listing (`index.jsp`) |
| `GET` | `/user/products` | `ROLE_USER` | Customer product catalog (`uproduct.jsp`) |
| `GET` | `/profileDisplay` | `ROLE_USER` | Display customer profile edit form (`updateProfile.jsp`) |
| `POST` | `/updateuser` | `ROLE_USER` | Update customer profile and refresh security principal |
| `GET` | `/logout` | Authenticated | Logs out customer and redirects to `/login` |
| `GET` | `/403` | Authenticated | Access denied view (`403.jsp`) |

### Admin Routes (`AdminController`)

| Method | Path | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/admin/login` | Public | Admin login page (`adminlogin.jsp`) |
| `POST` | `/admin/loginvalidate` | Public | Spring Security admin login processing URL |
| `GET` | `/admin/`, `/admin/Dashboard` | `ROLE_ADMIN` | Admin dashboard (`adminHome.jsp`) |
| `GET` | `/admin/index` | `ROLE_ADMIN` | Admin index view |
| `GET` | `/admin/categories` | `ROLE_ADMIN` | List all categories (`categories.jsp`) |
| `POST` | `/admin/categories` | `ROLE_ADMIN` | Create a new category |
| `POST` | `/admin/categories/update` | `ROLE_ADMIN` | Update category name |
| `POST` | `/admin/categories/delete` | `ROLE_ADMIN` | Delete category by ID |
| `GET` | `/admin/products` | `ROLE_ADMIN` | List all products (`products.jsp`) |
| `GET` / `POST` | `/admin/products/add` | `ROLE_ADMIN` | Render add-product form (`productsAdd.jsp`) / save product |
| `GET` / `POST` | `/admin/products/update/{id}` | `ROLE_ADMIN` | Render update form (`productsUpdate.jsp`) / update product |
| `POST` | `/admin/products/delete` | `ROLE_ADMIN` | Delete product by ID |
| `GET` | `/admin/customers` | `ROLE_ADMIN` | View all registered customers (`displayCustomers.jsp`) |
| `GET` | `/admin/profileDisplay` | `ROLE_ADMIN` | Display admin profile edit form |
| `POST` | `/admin/updateuser` | `ROLE_ADMIN` | Update admin profile |
| `GET` | `/admin/logout` | `ROLE_ADMIN` | Logs out admin and redirects to `/admin/login` |

## Security Model

- `SecurityConfiguration` defines two ordered `SecurityFilterChain` beans:
  1. `@Order(1)` `AdminConfigurationAdapter`: secures `/admin/**` (except `/admin/login`) for role `ADMIN`.
  2. `@Order(2)` `UserConfigurationAdapter`: secures all other routes (`/**`, except `/login`, `/register`, `/newuserregister`) for role `USER`.
- `UserDetailsService` maps `ROLE_ADMIN` in the `CUSTOMER` table to Spring Security role `ADMIN`, and all other user roles (such as `ROLE_NORMAL`) to `USER`.
- CSRF protection is enabled by default for form submissions.

## Testing

Run the test suite with Maven:

```bash
./mvnw test
```

Or run a full verification build:

```bash
./mvnw clean verify
```

Current tests include:
- `CartProductTest` and `CartProductIdTest` (unit tests for cart composite key and entity mapping).
- `JtSpringProjectApplicationTests` (`@SpringBootTest` context load test — requires a running MySQL instance matching `application.properties`).

## CI/CD & Roadmap

- **CI/CD:** A declarative Jenkins pipeline is provided in `jenkins file` with `Checkout`, `Build`, `Test`, and `Deploy` stages.
- **Roadmap:** See [roadmap.md](roadmap.md) for planned improvements (Docker Compose setup, Java 17 / Spring Boot 3 migration, full cart/checkout workflows, and expanded test coverage).

## Troubleshooting

- **`Could not resolve placeholder 'db.driver'` (or Hibernate bean failure):** Verify all `db.*` and `hibernate.*` keys are present in `src/main/resources/application.properties`.
- **Tests fail on startup:** Ensure MySQL is running and the credentials in `application.properties` are valid before running `mvn test`.
- **JSP views return 404:** Confirm `spring.mvc.view.prefix=/views/` and `spring.mvc.view.suffix=.jsp` are configured and your IDE working directory is set to the `java_pp` module root.
