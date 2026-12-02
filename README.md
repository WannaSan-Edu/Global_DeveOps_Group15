
# Global_DeveOps_Group15

## Build Status

Master Build Status

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/WannaSan-Edu/Global_DeveOps_Group15/main.yml?branch=master&style=flat-square)

Develop Build Status

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/WannaSan-Edu/Global_DeveOps_Group15/main.yml?branch=develop&style=flat-square)

![Workflow](https://github.com/WannaSan-Edu/Global_DeveOps_Group15/actions/workflows/main.yml/badge.svg)

[![License](https://img.shields.io/github/license/WannaSan-Edu/Global_DeveOps_Group15.svg?style=flat-square)](https://github.com/WannaSan-Edu/Global_DeveOps_Group15/blob/main/LICENSE)

[![Releases](https://img.shields.io/github/release/WannaSan-Edu/Global_DeveOps_Group15/all.svg?style=flat-square)](https://github.com/WannaSan-Edu/Global_DeveOps_Group15/releases)

[![codecov](https://codecov.io/gh/WannaSan-Edu/Global_DeveOps_Group15/branch/master/graph/badge.svg)](https://codecov.io/gh/WannaSan-Edu/Global_DeveOps_Group15)

---

## Group Contribution

**Group Name:** Group 15

| Matriculation Number | Code Review 1 | Code Review 2 |
|:---:|--------------:|--------------:|
| 40870398 | 16.65 | 19.99 |
| 40870396 | 16.65 | 19.99 |
| 40870392 | 16.65 | 15.00 |
| 40870394 | 16.65 | 15.00 |
| 40870384 | 16.65 | 15.00 |
| 40870393 | 16.65 | 15.00 |
| **Total (Rounded)** | **100** | **100** |

**Note:** The totals are rounded to the nearest whole number.
The exact totals are 99.90 for Code Review 1 and
99.98 for Code Review 2.

---

## 1. System Introduction

Global_DeveOps_Group15 is a Java-based Population Reporting System developed to retrieve, process, and display geographical and population information from a MySQL database.

The system provides a range of population reports covering 32 user stories (US01–US32). These include worldwide country rankings, city population reports, capital city statistics, population breakdowns by continent, region and country, total population reports, and population statistics for selected languages.

The application is developed using Java, with MySQL serving as the primary database for storing geographical and population data. Apache Maven is used to manage project dependencies and automate the build process. Docker and Docker Compose provide containerisation and support a consistent application and database environment.

The project adopts DevOps practices to improve software quality, collaboration, maintainability, and development efficiency. Git and GitHub are used for version control, branch management, issue tracking, and collaborative development. GitHub Actions supports Continuous Integration (CI) by automating configured build and testing workflows.

Software quality is supported through unit testing and integration testing, helping to verify application functionality and database interactions. Project documentation, bug reporting, and screenshot evidence are maintained to support testing, troubleshooting, and project evaluation.

The overall objective is to deliver a reliable, maintainable, and well-documented Population Reporting System while demonstrating the practical application of software engineering and DevOps principles throughout the software development lifecycle.


---

## 2. System Requirements

System requirements define the hardware, software, and development tools required to develop, build, run, test, and maintain the Global_DeveOps_Group15 Population Reporting System.

### 2.1 Hardware Requirements

| Component | Requirement |
|---|---|
| Processor | A modern multi-core processor capable of supporting Java development tools and Docker containers |
| Memory (RAM) | 8 GB recommended; 16 GB is preferable when running multiple containers and development tools simultaneously |
| Storage | Sufficient available storage for source code, Maven dependencies, MySQL database files, and Docker images |
| Network | Internet connection required for GitHub operations, Maven dependency downloads, and Docker image downloads |

**Note:** These specifications are recommended development requirements and have not been established as minimum system requirements.

### 2.2 Software Requirements

| Software / Tool | Purpose |
|---|---|
| Operating System | Windows, macOS, or Linux with compatible Java and Docker support |
| Java Development Kit (JDK) | Compiles and executes the Java application |
| Apache Maven | Manages project dependencies and automates the build process |
| IntelliJ IDEA | Provides an integrated development environment for Java coding, debugging, and project management |
| Git | Tracks source-code changes and supports branch management |
| GitHub | Hosts the project repository and supports collaboration, issue tracking, and pull requests |
| Docker | Builds and runs application and database containers |
| Docker Compose | Defines and manages the application and database services |
| MySQL | Stores geographical, country, city, and population information |
| GitHub Actions | Automates configured continuous integration workflows |
| JUnit | Supports automated unit testing and other configured tests |

**Version Compatibility:** The JDK, Maven, MySQL, and Docker versions must be compatible with the project's actual configuration. Refer to `pom.xml`, the Dockerfile, and the Docker Compose configuration for the versions used by the project.

### 2.3 Project Configuration

The following files and components support the development, configuration, execution, and maintenance of the application.

| File / Component | Purpose |
|---|---|
| `pom.xml` | Defines Maven dependencies, plugins, and build configuration |
| `Dockerfile` | Defines the instructions for building the application Docker image |
| `compose.yaml` or `docker-compose.yml` | Defines and configures the application and database services |
| `.github/workflows/` | Contains GitHub Actions workflow configuration files for automated builds and tests |
| Java source files | Implement application functionality, business logic, and database operations |
| MySQL database | Stores the geographical and population data required by the application |
| `README.md` | Documents the project overview, requirements, setup instructions, and evidence |
| `Report_Result/img/` | Stores screenshots demonstrating the results of the implemented user stories |

### 2.4 Configuration and Security

- Database connection settings should be configured consistently across the Java application and Docker environment.
- Database credentials should be managed securely using environment variables or an appropriate configuration mechanism.
- Sensitive information, including real database passwords, must not be committed to the public GitHub repository.
- Docker Compose should configure the required application and database services correctly.
- Maven dependencies and plugins should use compatible and maintained versions.


---

## 3. User Requirements

User requirements define the functional capabilities and quality attributes expected from the Global_DeveOps_Group15 Population Reporting System. They describe what the application should provide to users and the standards that should guide its development, testing, and maintenance.

### 3.1 Functional Requirements

The application is designed to implement 32 user stories (US01–US32), providing geographical and population information through a range of reporting functions.

The functional requirements are grouped into the following categories:

| Category | User Stories | Functional Requirement |
|---|---|---|
| Country Population Reports | US01–US06 | Retrieve and display countries worldwide, by continent, or by region, ordered by population, including top N results |
| City Population Reports | US07–US16 | Retrieve and display cities worldwide or within a selected continent, region, country, or district, including top N results |
| Capital City Reports | US17–US22 | Retrieve and display capital cities worldwide or within a selected continent or region, including population rankings and top N results |
| Population Breakdown Reports | US23–US25 | Display population breakdowns by continent, region, and country, including city and non-city populations and their percentages |
| Total Population Reports | US26–US31 | Calculate and display the total population of the world, a selected continent, region, country, district, or city |
| Language Population Reports | US32 | Retrieve and display the populations speaking Chinese, English, Hindi, Spanish, and Arabic, including their percentages of the world population |

The application should retrieve relevant information from the MySQL database and present the results in a clear and understandable format.

### 3.2 Non-Functional Requirements

Non-functional requirements define the quality attributes and operational expectations of the application.

| ID | Requirement | Expected Outcome |
|---|---|---|
| NFR01 | Reliability | The application handles expected failures appropriately and provides meaningful error information |
| NFR02 | Maintainability | Source code is organised, readable, and structured to support future modifications |
| NFR03 | Usability | Reports, prompts, and error messages are clear and understandable to users |
| NFR04 | Compatibility | The application works with the configured Java, Maven, MySQL, and Docker versions |
| NFR05 | Security | Database credentials and sensitive configuration information are managed securely |
| NFR06 | Reproducibility | Docker Compose supports a consistent and repeatable application and database environment |
| NFR07 | Testability | Application functionality and database interactions can be verified through appropriate automated tests |

### 3.3 Requirement Verification

The functional and non-functional requirements should be verified through appropriate testing and supporting evidence.

- Functional requirements should be checked against their corresponding user stories (US01–US32).
- Unit tests should verify individual application functions.
- Integration tests should verify interactions between the application and MySQL database.
- Docker Compose should be tested to confirm that the required services can start correctly.
- GitHub Actions should be checked to confirm that configured build and testing workflows execute successfully.
- Screenshots and test results should be maintained as supporting evidence.

**Note:** Non-functional requirements represent project quality objectives. Their achievement should only be claimed after appropriate verification and testing.


---

## 4. DevOps and Team Collaboration Requirements

The project follows DevOps practices to improve collaboration, automate development processes, maintain software quality, and support consistent application deployment.

### 4.1 Version Control and Collaboration

Git and GitHub are used to manage source code, track project changes, and support collaboration among team members.

The team follows the following version control practices:

- **Version Control:** Git tracks changes to application source code and project documentation.
- **Branch Management:** Feature branches allow team members to work on separate tasks without directly affecting the main development branch.
- **Pull Requests:** Pull requests support code reviews and controlled integration of changes.
- **Merge Conflict Resolution:** Conflicts are identified and resolved before changes are merged into the target branch.
- **Commit Messages:** Meaningful commit messages describe the purpose of each change.
- **Code Review:** Team members review proposed changes to improve code quality and identify potential issues before integration.

### 4.2 Build Automation and Continuous Integration

Apache Maven and GitHub Actions support the project's build and continuous integration processes.

The project uses the following practices:

- **Dependency Management:** Maven manages project dependencies and plugin configurations through `pom.xml`.
- **Build Automation:** Maven automates the application compilation and packaging process.
- **Continuous Integration:** GitHub Actions executes configured workflows when their specified triggers occur.
- **Automated Testing:** Unit tests and integration tests are executed when included in the configured workflows.
- **Failure Investigation:** Build and test failures are investigated and resolved before changes are considered ready for integration.
- **Build Verification:** Successful workflow executions provide evidence that the configured build and testing processes have completed successfully.

### 4.3 Containerisation and Database Management

Docker and Docker Compose support a consistent environment for running the application and MySQL database.

The project follows these practices:

- **Containerisation:** Docker packages the application into a container image.
- **Service Orchestration:** Docker Compose defines and manages the application and database services.
- **Database Configuration:** Database hostnames, ports, usernames, and connection settings must match the actual environment configuration.
- **Service Availability:** The application should handle database startup delays and connection failures appropriately.
- **Environment Consistency:** Docker Compose helps provide a repeatable development and execution environment.
- **Database Security:** Sensitive database credentials should be managed securely and excluded from public source-code commits.

### 4.4 Documentation and Project Management

GitHub provides tools for documenting project activities, tracking progress, and coordinating team contributions.

The team follows these practices:

- **Project Documentation:** README.md describes the project overview, requirements, setup instructions, and implementation evidence.
- **Task Management:** GitHub Projects is used to organise tasks and monitor development progress.
- **Issue Tracking:** GitHub Issues records bugs, development tasks, and problems requiring investigation.
- **Contribution Tracking:** Team members maintain accurate records of their contributions and assigned responsibilities.
- **Coding Standards:** Team members follow agreed coding conventions and project development guidelines.
- **Code of Conduct:** The team follows the repository's Code of Conduct to maintain a respectful and collaborative working environment.
- **Documentation Maintenance:** Project documentation is updated when significant implementation or configuration changes occur.


---

## 5. Requirements Implementation Status

All 32 user stories (US01–US32) have been implemented and successfully verified through application testing.

**Verified requirements implemented:** 32 out of 32

**Implementation percentage:** 100%

### Calculation

`(Verified requirements / Total requirements) × 100`

`(32 / 32) × 100 = 100%`

### Verification Summary

| Category | User Stories | Status |
|---|---|---|
| Country Population Reports | US01–US06 | Verified |
| City Population Reports | US07–US16 | Verified |
| Capital City Reports | US17–US22 | Verified |
| Population Breakdown Reports | US23–US25 | Verified |
| Total Population Reports | US26–US31 | Verified |
| Language Population Reports | US32 | Verified |
| **Total** | **32/32** | **100%** |

### Verification Evidence

- All 32 user stories were tested through the application.
- The expected results were obtained during testing.
- Screenshots of the implemented requirements are maintained in `Report_Result/img/`.
- Supporting evidence is referenced in the Requirement Evidence Table.

**Implementation Status: 100% – All 32 user stories successfully implemented and verified.**


### 5.1 Requirement Evidence Table

Save the screenshots in `Report_Result/img/` and use the matching filenames below. Replace each `[Yes/No]` with the actual result after testing.

| ID | Name | Met   | Screenshot                           |
|---|---|-------|--------------------------------------|
| US01 | All countries worldwide, ordered by population from largest to smallest | [Yes] | ![US01](Report_Result/img/US_01.jpg) |
| US02 | All countries in a selected continent, ordered by population | [Yes] | ![US02](Report_Result/img/US_02.jpg) |
| US03 | All countries in a selected region, ordered by population | [Yes] | ![US03](Report_Result/img/US_03.jpg) |
| US04 | Top N most populated countries worldwide | [Yes] | ![US04](Report_Result/img/US_04.jpg) |
| US05 | Top N most populated countries in a selected continent | [Yes] | ![US05](Report_Result/img/US_05.jpg) |
| US06 | Top N most populated countries in a selected region | [Yes] | ![US06](Report_Result/img/US_06.jpg) |
| US07 | All cities worldwide, ordered by population | [Yes] | ![US07](Report_Result/img/US_07.jpg) |
| US08 | All cities in a selected continent, ordered by population | [Yes] | ![US08](Report_Result/img/US_08.jpg) |
| US09 | All cities in a selected region, ordered by population | [Yes] | ![US09](Report_Result/img/US_09.jpg) |
| US10 | All cities in a selected country, ordered by population | [Yes] | ![US10](Report_Result/img/US_10.jpg) |
| US11 | All cities in a selected district, ordered by population | [Yes] | ![US11](Report_Result/img/US_11.jpg) |
| US12 | Top N most populated cities worldwide | [Yes] | ![US12](Report_Result/img/US_12.jpg) |
| US13 | Top N most populated cities in a selected continent | [Yes] | ![US13](Report_Result/img/US_13.jpg) |
| US14 | Top N most populated cities in a selected region | [Yes] | ![US14](Report_Result/img/US_14.jpg) |
| US15 | Top N most populated cities in a selected country | [Yes] | ![US15](Report_Result/img/US_15.jpg) |
| US16 | Top N most populated cities in a selected district | [Yes] | ![US16](Report_Result/img/US_16.jpg) |
| US17 | All capital cities worldwide, ordered by population | [Yes] | ![US17](Report_Result/img/US_17.jpg) |
| US18 | All capital cities in a selected continent, ordered by population | [Yes] | ![US18](Report_Result/img/US_18.jpg) |
| US19 | All capital cities in a selected region, ordered by population | [Yes] | ![US19](Report_Result/img/US_19.jpg) |
| US20 | Top N most populated capital cities worldwide | [Yes] | ![US20](Report_Result/img/US_20.jpg) |
| US21 | Top N most populated capital cities in a selected continent | [Yes] | ![US21](Report_Result/img/US_21.jpg) |
| US22 | Top N most populated capital cities in a selected region | [Yes] | ![US22](Report_Result/img/US_22.jpg) |
| US23 | Population breakdown by continent, including city and non-city populations and percentages | [Yes] | ![US23](Report_Result/img/US_23.jpg) |
| US24 | Population breakdown by region, including city and non-city populations and percentages | [Yes] | ![US24](Report_Result/img/US_24.jpg) |
| US25 | Population breakdown by country, including city and non-city populations and percentages | [Yes] | ![US25](Report_Result/img/US_25.jpg) |
| US26 | Total world population | [Yes] | ![US26](Report_Result/img/US_26.jpg) |
| US27 | Total population of a selected continent | [Yes] | ![US27](Report_Result/img/US_27.jpg) |
| US28 | Total population of a selected region | [Yes] | ![US28](Report_Result/img/US_28.jpg) |
| US29 | Total population of a selected country | [Yes] | ![US29](Report_Result/img/US_29.jpg) |
| US30 | Total population of a selected district | [Yes] | ![US30](Report_Result/img/US_30.jpg) |
| US31 | Total population of a selected city | [Yes] | ![US31](Report_Result/img/US_31.jpg) |
| US32 | Population speaking Chinese, English, Hindi, Spanish, and Arabic, including percentages of the world population | [Yes] | ![US32](Report_Result/img/US_32.jpg) |

**Evidence requirements:**

The implementation status of each user story must be supported by clear and verifiable evidence.

The following evidence requirements are followed:

1. Capture screenshots from the running application showing the actual output for each implemented user story.
2. Save each screenshot using its corresponding filename in `Report_Result/img/`.
3. Commit all requirement screenshots to the GitHub repository.
4. Verify that every screenshot link opens correctly on GitHub.
5. Mark a requirement as `Yes` only when the functionality has been implemented and successfully verified.
6. Mark a requirement as `No` if it has not been implemented or cannot be verified.
7. Ensure that the total number of verified requirements and the implementation percentage match the `Yes` entries in the Requirement Evidence Table.
8. Check all requirement titles against the original coursework specification and project backlog to ensure accuracy.

**Evidence Integrity:** All screenshots and implementation results must represent the actual application output. Evidence must not be fabricated or presented as successful if the corresponding functionality has not been verified.

---

## 6. Expected Outcomes

The expected outcomes of the Global_DeveOps_Group15 project are:

1. A Java-based application that generates geographical and population reports according to the implemented user stories.
2. MySQL database integration for retrieving and processing geographical and population information.
3. A consistent and repeatable application environment using Docker and Docker Compose.
4. A collaborative software development workflow using Git and GitHub, including branch management, pull requests, and code reviews.
5. Automated build and testing workflows using Apache Maven and GitHub Actions, where configured.
6. Complete project documentation and supporting screenshot evidence for the 32 user stories.
7. Accurate implementation status reporting and transparent team contribution records.
8. Improved software quality through appropriate testing, error handling, and maintainable source code.

**Note:** These outcomes describe the project objectives. All final claims must reflect functionality that has actually been implemented, tested, and verified.

---

## 7. Project Setup and Execution

This section explains how to obtain, build, test, and run the Population Reporting System.

### 7.1 Prerequisites

Before setting up the project, ensure that the following software is installed:

| Software | Purpose |
|---|---|
| Java Development Kit (JDK) | Compiling and running the Java application |
| Apache Maven | Managing dependencies and building the project |
| Git | Cloning the repository and managing source code |
| Docker | Building and running containers |
| Docker Compose | Running the application and database services |

**Note:** Use the software versions compatible with the project's actual configuration.

### 7.2 Clone the Repository

Open a terminal and execute:

```bash
git clone https://github.com/WannaSan-Edu/Global_DeveOps_Group15.git

cd Global_DeveOps_Group15
```

### 7.3 Build the Application

Build the application using Maven:

```bash
mvn clean package
```

This command cleans previous build files, compiles the source code, runs the tests configured in the Maven lifecycle, and packages the application if the build succeeds.

### 7.4 Run Automated Tests

Execute the Maven test command:

```bash
mvn test
```

Review the test results and confirm that the expected tests pass.

### 7.5 Run with Docker Compose

Build and start the configured application and database services:

```bash
docker compose up --build
```

Check the running containers in another terminal:

```bash
docker compose ps
```

Review the application logs to verify that the application starts and establishes a successful database connection.

To stop the services, execute:

```bash
docker compose down
```

**Important:** These instructions assume that the repository contains the required Maven, Docker, and Docker Compose configuration. All commands must be tested successfully before final submission.

---

## 8. Licence

The project is distributed under the Apache License 2.0.

Refer to the repository's [LICENSE](LICENSE) file for the complete licence terms.

---

## 9. Project Links

The following links provide access to the project's repository, development workflows, releases, and issue tracking.

- [GitHub Repository](https://github.com/WannaSan-Edu/Global_DeveOps_Group15)
- [GitHub Actions](https://github.com/WannaSan-Edu/Global_DeveOps_Group15/actions)
- [GitHub Releases](https://github.com/WannaSan-Edu/Global_DeveOps_Group15/releases)
- [GitHub Issues](https://github.com/WannaSan-Edu/Global_DeveOps_Group15/issues)

---

## 10. Final Submission Checklist

Before submitting the project, verify that all the following requirements have been completed:

### Repository and Documentation

- [ ] Submit the GitHub repository clone URL to Moodle.
- [ ] Include all five required repository badges.
- [ ] Verify that the master and develop build badges display the correct workflow status.
- [ ] Configure the code coverage badge to report actual test coverage.
- [ ] Confirm that the GitHub release and LICENSE file are available.
- [ ] Review the README for accuracy, consistency, and completeness.

### Requirements and Evidence

- [ ] Include implementation status and screenshot evidence for all 32 user stories.
- [ ] Verify that every screenshot link opens correctly on GitHub.
- [ ] Check that the implementation count and percentage match the verified requirements.
- [ ] Confirm that requirement titles match the original coursework specification.

### Testing and Deployment

- [ ] Verify that the Maven build completes successfully.
- [ ] Verify that unit tests pass.
- [ ] Verify that integration tests pass.
- [ ] Confirm that Docker Compose starts the required services.
- [ ] Verify successful application and database connectivity.
- [ ] Confirm that GitHub Actions workflows execute successfully.

### Team Contribution and Version Control

- [ ] Complete the contribution records using the team's agreed scores.
- [ ] Verify that contribution calculations are accurate.
- [ ] Ensure that required pull requests and code reviews are documented.
- [ ] Merge the reviewed and approved changes into the master branch.
- [ ] Verify that master contains the intended final submission.
- [ ] Confirm that all final documentation, application code, and screenshots are committed to the repository.

**Final Reminder:** The submitted repository must accurately represent the work completed by the group. Do not report unverified functionality, fabricated screenshots, or unagreed contribution scores.

