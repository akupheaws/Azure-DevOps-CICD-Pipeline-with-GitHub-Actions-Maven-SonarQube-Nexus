# Azure DevOps CI/CD Pipeline with GitHub Actions, Maven, SonarQube, and Nexus  

![Build Status](https://img.shields.io/github/actions/workflow/status/akupheaws/Azure-DevOps-CICD-Pipeline-with-GitHub-Actions-Maven-SonarQube-Nexus/ci-cd.yml?branch=main)  
![SonarQube Quality Gate](https://img.shields.io/badge/SonarQube-Passed-brightgreen?logo=sonarqube&style=flat)  
![Maven](https://img.shields.io/badge/Maven-Build-blue?logo=apache-maven)  
![Nexus](https://img.shields.io/badge/Nexus-Deployed-success?logo=sonatype)  

This project demonstrates a **complete CI/CD pipeline** implementation that integrates **GitHub Actions** with **Maven build automation**, **SonarQube code quality analysis**, and **Nexus artifact repository management**. It is designed to showcase best practices for building, testing, analyzing, and deploying Java-based applications in a secure and automated way.

---

## 🚀 Features

- **Continuous Integration (CI)**  
  - Automated build with **Maven**  
  - Unit and integration tests  
  - Code quality checks using **SonarQube**

- **Continuous Delivery (CD)**  
  - Artifact versioning and publishing to **Nexus Repository**  
  - Secure dependency management  
  - Automated deployment pipeline with GitHub Actions

- **DevOps Best Practices**  
  - Infrastructure as Code with GitHub Actions  
  - Secure handling of secrets and credentials  
  - Modular and reusable workflow design  

---

## 📂 Project Structure

```
.
├── .github/workflows/   # GitHub Actions pipeline definitions
├── src/                 # Application source code (Java + Maven)
├── pom.xml              # Maven build configuration
└── README.md            # Project documentation
```

---

## ⚙️ Prerequisites

Before running the pipeline, ensure you have:

- A **GitHub repository** with Actions enabled  
- **Java 11+** installed  
- **Maven** installed locally  
- **SonarQube server** running (local or remote)  
- **Nexus Repository Manager** instance for artifact storage  

---

## 🔧 Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/akupheaws/Azure-DevOps-CICD-Pipeline-with-GitHub-Actions-Maven-SonarQube-Nexus.git
   cd Azure-DevOps-CICD-Pipeline-with-GitHub-Actions-Maven-SonarQube-Nexus
   ```

2. **Configure Secrets in GitHub**
   - `SONAR_TOKEN` → SonarQube authentication token  
   - `NEXUS_USERNAME` & `NEXUS_PASSWORD` → Nexus credentials  
   - `NEXUS_URL` → Nexus repository URL  

3. **Run the Pipeline**
   - Push changes to `main` or open a PR  
   - GitHub Actions will automatically trigger the CI/CD workflow  

---

## 🛠️ GitHub Actions Workflow

The CI/CD pipeline consists of the following jobs:

1. **Build & Test**  
   - Runs `mvn clean install`  
   - Executes unit & integration tests  

2. **Code Quality Scan**  
   - Runs **SonarQube analysis** on the codebase  

3. **Publish Artifacts**  
   - Uploads built JAR/WAR files to **Nexus**  

---

## 📊 Monitoring & Reporting

- **SonarQube Dashboard** → Code coverage, bugs, vulnerabilities, and code smells  
- **GitHub Actions Dashboard** → Build & deployment logs  
- **Nexus Repository** → Artifact version management  

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repo  
2. Create a new branch (`feature/your-feature`)  
3. Commit your changes  
4. Push to your fork  
5. Create a Pull Request  

---

## 📜 License  

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.  
