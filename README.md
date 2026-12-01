# E-Commerce UI Test Automation

> This project was developed in 2022 as part of the **FWD Scholarship** program, in collaboration with the Ministry of Communications and Information Technology (Egypt) and Udacity, within the Front-End Testing Nanodegree.

UI test automation for the [nopCommerce demo store](https://demo.nopcommerce.com/), built with **Java, Selenium WebDriver, Cucumber (BDD) and TestNG**, managed with **Maven**.

## Features Covered

| Feature file | Area |
|---|---|
| `F01_Register.feature` | Registration |
| `F02_LogIn.feature` | Login (valid and invalid credentials) |
| `F03_currencies.feature` | Currencies |
| `F04_Search.feature` | Search by product name and SKU |
| `F05_hoverCategories.feature` | Hover categories |
| `F06_homeSliders.feature` | Home page sliders |
| `F07_followUs.feature` | Follow us links |
| `F08_Wishlist.feature` | Wishlist |

## Tech Stack

- Java 8
- Selenium 4.4.0
- Cucumber 7.6.0 (`cucumber-java`, `cucumber-testng`)
- TestNG 7.5
- Maven (Surefire 3.0.0-M4)

## Prerequisites

- JDK 8
- Maven
- Google Chrome and a ChromeDriver version that matches it

The repo includes `src/main/resources/chromedriver.exe` for Windows.

## Run

```bash
mvn test
```

The runner (`src/test/java/Org/example/testRunner/runners.java`) executes the scenarios tagged `@smoke`.

Reports are written to:
- `target/cucumber.html`
- `target/cucumber-html-reports/` (generated during the `verify` phase)

> **Note:** `Hooks.java` builds the ChromeDriver path with Windows separators, so the suite currently runs on Windows only.

## Project Structure

```
src/
├── main/resources/
│   ├── features/            # Gherkin feature files (F01–F08)
│   └── chromedriver.exe
└── test/java/Org/example/
    ├── Pages/               # Page classes (P01–P03)
    ├── stepDefs/            # Step definitions and Hooks (open/close browser)
    └── testRunner/          # TestNG + Cucumber runner
```
