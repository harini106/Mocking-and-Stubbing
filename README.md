# Exercise 1: Mocking and Stubbing using Mockito

## Overview

This project demonstrates the use of **Mockito** to create mock objects and stub method behavior for unit testing.

Mockito allows testing a class independently by replacing external dependencies with mock objects.

---

## Project Structure

```text
Exercise1_Mocking_Stubbing/
│── README.md
│── ExternalApi.java
│── MyService.java
└── MyServiceTest.java
```

---

## Objective

- Create a mock object using Mockito.
- Stub method behavior using `when().thenReturn()`.
- Test a service without calling the actual external API.

---

## Concepts Used

- Mockito
- Mocking
- Stubbing
- JUnit 5
- Unit Testing

---

## Prerequisites

- Java JDK
- JUnit 5
- Mockito
- IntelliJ IDEA or Eclipse

---

## How to Run

1. Open the project.
2. Add JUnit and Mockito dependencies.
3. Run `MyServiceTest.java` as a JUnit Test.

---

## Expected Output

The test passes successfully and verifies that the mocked API returns the predefined value.

---

## Learning Outcomes

- Understand mocking using Mockito.
- Stub method responses.
- Write isolated unit tests.
- Test services without external dependencies.

---

## Author

**Harini**
