<!-- OT Microservices Full Stack Setup Guide -->

| **Author** | **Created On** | **Last Updated** | **Document Version** |
| ---------- | -------------- | ---------------- | -------------------- |
| **Shreya Jaiswal** | 14-01-2024 | 17-01-2024 | V1 |
| **Parasharam Desai** | 14-01-2024 | 17-01-2024 | V1 |

***

<!-- Agenda -->
# Agenda

### 1. <a href="#introduction">Introduction</a>

### 2. <a href="#prerequisites">Prerequisites</a>

### 3. <a href="#system-requirements">System Requirements</a>

### 4. <a href="#runtime-prerequisites">Runtime Prerequisites</a>

### 5. <a href="#important-ports">Important Ports</a>
                                                                 
### 6. <a href="#architecture">Architecture</a>

### 7. <a href="#full-stack-setup">Full Stack Setup</a>

### 8. <a href="#integration-with-backend">Integration With Backend</a>

### 9. <a href="#error-handling">Error Handling</a>

### 10. <a href="#faqs">FAQs</a>

### 11. <a href="#conclusion">Conclusion</a>

### 12. <a href="#contact-information">Contact Information</a>

### 13. <a href="#reference">Reference</a>

***

<!-- Introduction -->
# Introduction {#introduction}

"Our OT microservices full stack setup is crafted with a modern and modular architecture, prioritizing scalability and efficiency. The system features dedicated APIs for managing employees (**Employee**), salaries (**Salary**), and attendance(**Attendance**), ensuring precision in workforce-related processes.

At the heart of our system lies **PostgreSQL**, a reliable database renowned for handling structured data, providing a robust foundation for crucial business information. **ScyllaDB**, a powerful NoSQL database, excels in efficiently managing large datasets, making it particularly valuable in scenarios where high performance and scalability are essential. Additionally, **Redis** plays a crucial role as an in-memory data store, enhancing system responsiveness by quickly providing access to frequently used information.

This combination of technologies forms the backbone of our microservices, delivering a solution that meets the demands of various industries, including manufacturing, energy, and utilities."

***

<!-- Prerequisites -->
# Prerequisites {#prerequisites}

Before you proceed with the setup, make sure you have reviewed the following documentation:

| **APIs/Software** | **Link** |
| ----------------- | -------- |
| Attendance API | <a href="https://github.com/avengers-p7/Documentation/blob/main/OT%20Micro%20Services/Application/Attendance_API.md">Attendance API Documentation</a> |
| Salary API | <a href="https://github.com/avengers-p7/Documentation/blob/main/OT%20Micro%20Services/Application/Salary_API.md">Salary API Documentation</a> |
| Employee API | <a href="https://github.com/avengers-p7/Documentation/blob/main/OT%20Micro%20Services/Application/Employee_API.md">Employee API Documentation</a> |
| Redis Link | <a href="https://github.com/avengers-p7/Documentation/blob/main/OT%20Micro%20Services/Software/Redis.md">Redis Documentation</a> |
| ScyllaDB Link | <a href="https://github.com/avengers-p7/Documentation/blob/main/OT%20Micro%20Services/Software/ScyllaDB.md">ScyllaDB Documentation</a> |
| PostgreSQL Link | <a href="https://github.com/avengers-p7/Documentation/blob/main/OT%20Micro%20Services/Software/PostgresSQL.md">PostgreSQL Documentation</a> |

***

<!-- System Requirements -->
# System Requirements {#system-requirements}

|   System Requirement              |             Minimum                     |
|-----------------------------------|-----------------------------------------|
| Processor/Instance Type           |                                         | 
| RAM                               |                                         |
| Disk Space                        |                                         |
| OS Required (Linux Distributions) |                                         |

***

<!-- Runtime Prerequisites -->
# Runtime Prerequisites {#runtime-prerequisites}

Before you initiate the setup, ensure that the following tools are installed with the specified versions:

|          Tool            |                Version     | 
| ------------------------ |----------------------------|
|                          |                            |
|                          |                            |
|                          |                            |

***

<!-- Important Ports -->
# Important Ports {#important-ports}

Specify the important ports used by the microservices and their descriptions.

|  Ports                   |          Description       | 
| ------------------------ |----------------------------|
| 22                       | SSH port                   |
| 3000                     | Default REACTJS port       |
| 5432                     | PostgreSQL port            |
| 6379                     | Redis port                 |
| 8080                     | All API ports (Collective)  |
| 9042                     | Scylla DB port             |

***

<!-- Architecture -->
# Architecture {#architecture}

![image](https://github.com/Parasharam-DevOps/Avenger-P7/assets/132131379/57b0df34-d415-4c50-abc2-240add12e423)

***

<!-- Error Handling -->
# Error Handling {#error-handling}

Document common errors and their resolutions during the setup and usage of the microservices.

***

<!-- Conclusion -->
# Conclusion {#conclusion}

...

***

<!-- Contact Information -->
# Contact Information {#contact-information}

| Name                 | Email                      |
| -------------------- | -------------------------- |
| Shreya Jaiswal       | shreya.jaiswal.snatak@mygurukulam.co |                          
| Parasharam Desai     |  parasharam.desai.snaatak@mygurukulam.co                          |

***

<!-- Reference -->
# Reference {#reference}

Include any external sources or references used in the documentation.

| Source               | Description                |
| -------------------- | -------------------------- |
| Source 1             | Description 1              |
| Source 2             | Description 2              |
| Source 3             | Description 3              |
