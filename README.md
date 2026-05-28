# Online Vehicle Service and Fuel Station Management System

## Project Overview

This project is a Java web application for managing vehicle service bookings, fuel station logs, users, staff, and vehicle records. It uses JSP and Servlets to deliver a web-based interface for customers and staff.

## Features

- User registration and login
- Customer profile management
- Vehicle management for registered customers
- Service booking creation and tracking
- Staff login and management
- Fuel log entry and history tracking
- Administrative views for users, vehicles, bookings, and fuel logs

## Technology Stack

- Java Servlet / JSP web application
- MySQL database
- JDBC for database access
- Apache Tomcat (or any compatible Servlet container)
- JSTL for JSP view rendering

## Project Structure

- `src/main/java/com/autocare/model/` - Java model classes (`User`, `Staff`, `Vehicle`, `Booking`, `FuelLog`)
- `src/main/java/com/autocare/service/` - Business logic and data access services
- `src/main/java/com/autocare/servlet/` - Servlet controllers for request handling
- `src/main/java/com/autocare/util/` - Database connection utilities
- `src/main/webapp/` - JSP pages, static files, and web application content
- `src/main/webapp/WEB-INF/` - Deployment descriptors and libraries
- `Database.sql` - SQL script for database creation, tables, sample data, and views

## Prerequisites

- Java JDK 8 or later
- Apache Tomcat 8.x/9.x/10.x (or similar Java EE servlet container)
- MySQL 5.7 / 8.x
- MySQL Connector/J driver (`mysql-connector-j-9.1.0.jar` is already included in `WEB-INF/lib`)

## Database Setup

1. Start MySQL server.
2. Run the SQL script from `Database.sql` to create the database, tables, sample records, and views.

```sql
-- From MySQL shell or Workbench
SOURCE Database.sql;
```

3. Confirm the database connection settings in `src/main/java/com/autocare/util/ConnectionData.java`:

- `DATABASE = "autocare_db"`
- `USERNAME = "root"`
- `PASSWORD = "12345"`

Update these values if your MySQL credentials or database name differ.

## Deployment Instructions

### Option 1: Deploy to Apache Tomcat

1. Build the project into a WAR file using your IDE or build tool.
2. Copy the WAR to Tomcat's `webapps` folder.
3. Start Tomcat.
4. Open the browser at:

```
http://localhost:8080/Online-Vehicle-Service-and-Fuel-Station-Management-System/
```

### Option 2: Manual compile & deployment

1. Compile the Java source files in `src/main/java/`.
2. Place compiled `.class` files into `WEB-INF/classes` following package directories.
3. Ensure the required JAR files are in `WEB-INF/lib`:
   - `javax.servlet-3.1.jar`
   - `servlet-api.jar`
   - `jstl-1.2.jar`
   - `jstl-api-1.2.jar`
   - `mysql-connector-j-9.1.0.jar`
4. Deploy the web application structure to Tomcat's `webapps` directory as a WAR or exploded folder.

## Default Database Credentials

### Users

The sample data includes two customer users.

### Staff

The sample data includes staff accounts with roles:
- Admin
- Mechanic
- Fuel Staff

## Notes

- The application uses the MySQL Connector/J driver and requires the driver JAR in `WEB-INF/lib`.
- The project does not include a Maven or Gradle build file; deployment is typically handled by copying the web application to a servlet container.
- If you change the database credentials, update `src/main/java/com/autocare/util/ConnectionData.java` and optionally `DBConnection.java` if the JDBC URL changes.

## Recommended Improvements

- Add password hashing before storing passwords in the database.
- Add proper input validation and error handling in JSP pages and servlets.
- Introduce a build tool such as Maven or Gradle for easier dependency management and packaging.
- Add role-based access control for staff and user pages.

## License

This repository does not include a formal license file. Add a `LICENSE` if you want to publish or share the project publicly.
