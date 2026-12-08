# Selenium Java Mini Project

A beginner-friendly UI automation suite using **Java, Selenium WebDriver, Maven, and TestNG**.

## Application under test
https://www.saucedemo.com/

## Test cases
1. Valid login opens the Products page.
2. Invalid login displays an error message.
3. User can add a product to the shopping cart.

## Prerequisites
- Java JDK 17+
- Maven
- Google Chrome

Selenium Manager (included with Selenium 4) can manage the ChromeDriver automatically.

## Run tests
Open a terminal in this project folder and run:

```bash
mvn clean test
```

TestNG results are generated under `target/surefire-reports/`.

## Project structure
```text
SeleniumJavaMiniProject/
├── pom.xml
├── README.md
└── src/
    └── test/java/
        ├── base/
        │   └── BaseTest.java
        └── tests/
            ├── LoginTest.java
            └── CartTest.java
```

## GitHub
Create a new public GitHub repository and upload these project files. Do not add the `target/` folder.
