AOP-Lombok-Logger Project
Project Overview

This project demonstrates the use of Spring AOP, Lombok annotations, and logging in a Spring Boot application. It is designed to show how cross-cutting concerns such as logging, method execution tracking, and performance monitoring can be implemented cleanly without cluttering business logic.

Key Features:

Aspect-Oriented Programming (AOP) for modular cross-cutting concerns.

Lombok to reduce boilerplate code for getters, setters, constructors, and logging.

Centralized logging using @Slf4j (or @Log).

Technologies Used
Technology	Purpose
Java 21	Programming language
Spring Boot	Framework for dependency injection and REST APIs
Spring AOP	Implement cross-cutting concerns (logging, security, etc.)
Lombok	Reduces boilerplate code (@Data, @Slf4j, etc.)
Maven	Project and dependency management
Logback / SLF4J	Logging framework
Core Concepts
1️⃣ Aspect-Oriented Programming (AOP)

@Aspect: Marks a class as an aspect containing cross-cutting logic.

@Pointcut: Defines the point(s) in the code where the aspect will be applied (methods, classes, packages).

Advice: Code executed before, after, or around the join point. Types include:

@Before → executes before method

@After → executes after method

@AfterReturning → executes after successful completion

@AfterThrowing → executes after exception

@Around → wraps the method execution

2️⃣ Lombok

@Data → Generates getters, setters, toString(), hashCode(), and equals().

@Slf4j / @Log → Provides a logger instance automatically.

@AllArgsConstructor / @NoArgsConstructor → Generates constructors automatically.

3️⃣ Logging

Centralized logging using log.info(), log.debug(), and log.error()

AOP handles logging for method execution automatically, avoiding repetitive logging code.

Project Structure
src/main/java
│
├─ com.example.aspect
│   ├─ LoggingAspect.java      # Aspect class with pointcuts and advices
│
├─ com.example.controller
│   ├─ EmployeeController.java # REST API endpoints
│
├─ com.example.service
│   ├─ EmployeeService.java
│   └─ EmployeeServiceImpl.java # Business logic
│
├─ com.example.dto
│   ├─ Employee.java           # Data Transfer Object (DTO) with @Data
│
└─ com.example.Application.java # Spring Boot main class

How It Works

Controller Layer

Client calls REST API endpoints.

Service Layer

Business logic executes.

Aspect Layer

Logging aspect intercepts service or controller methods (defined via @Pointcut)

Logs method entry, exit, parameters, execution time, and exceptions.

DTO Layer

Data objects with Lombok @Data reduce boilerplate code.

Example: Logging Aspect
@Aspect
@Component
@Slf4j
public class LoggingAspect {

    @Pointcut("execution(* com.example.service.*.*(..))")
    public void serviceLayer() {}

    @Before("serviceLayer()")
    public void logBefore(JoinPoint joinPoint) {
        log.info("Entering method: " + joinPoint.getSignature());
    }

    @AfterReturning(pointcut = "serviceLayer()", returning = "result")
    public void logAfter(JoinPoint joinPoint, Object result) {
        log.info("Exiting method: " + joinPoint.getSignature() + " with result: " + result);
    }
}

Getting Started
Prerequisites

Java 21

Maven 3.8+

IDE (IntelliJ/Eclipse)

Postman or browser to test APIs

Run the Project
git clone <repository-url>
cd Aop-Lombok-Logger
mvn clean install
mvn spring-boot:run

Test APIs

Open Postman or browser:

GET http://localhost:8080/employees
POST http://localhost:8080/employees


Check console logs to see AOP logging in action.

Key Takeaways

AOP allows modularization of cross-cutting concerns.

Lombok reduces boilerplate, keeping code clean and readable.

Centralized logging improves maintainability and debugging.

Easy to extend for security, metrics, caching, and more.

Future Improvements

Add custom annotations for logging

Integrate Spring Security AOP for role-based access logging

Use asynchronous logging for performance

Add unit tests for aspects and services

Author

Himanshu Kushwaha
