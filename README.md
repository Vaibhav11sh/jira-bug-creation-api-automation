# 🐞 JIRA Bug Creation API Automation

This project automates the creation of bug issues in **JIRA Cloud** using **REST Assured** and **Java + TestNG**.  
It authenticates with JIRA using basic authentication and sends POST requests to create new issues in a specific project.

---

## 🚀 Features

- ✅ Create Bug Issues in JIRA Cloud via API
- ✅ Basic Authentication with encoded credentials
- ✅ REST Assured-based framework with TestNG
- ✅ JSON payload-based request structure
- ✅ Modular code structure for reusability

---

## 🛠️ Tech Stack

- Java 8+
- TestNG
- REST Assured
- Maven
- IntelliJ IDEA
- JIRA Cloud

---

## 📁 Project Structure
jira-bug-creation-api-automation/
│
├── src/
│ ├── test/
│ │ └── java/
│ │ └── jira/
│ │ └── CreateBugTest.java
│
├── payload/
│ └── bugPayload.json
│
├── testng.xml
├── pom.xml
└── README.md
