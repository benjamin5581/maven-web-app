# Maven Web App CI/CD Pipeline

An automated CI/CD pipeline for building, analyzing, packaging, deploying, and containerizing a Java web application (`01-maven-web-app`) using Jenkins on AWS EC2.

## Pipeline Stages

* **Clone Repository:** Pulls source code and the `Jenkinsfile` from `master`
* **Maven Build:** Compiles and packages `target/maven-web-app.war` using `mvn clean package`
* **SonarQube Analysis & Quality Gate:** Runs static code analysis and waits for the Quality Gate check to pass
* **Publish WAR to Nexus:** Uploads the built WAR artifact and metadata to the Nexus Maven releases repository
* **Deploy WAR to Tomcat:** Deploys the WAR file to Apache Tomcat via the Tomcat Manager deployment step
* **Docker Build & Push:** Builds a Tomcat-based Docker image and pushes it to Docker Hub (`benjaminpeter55/app:latest`)[cite: 2, 3, 6, 7]

## Stack & Tools

* **CI/CD:** Jenkins Pipeline (`Jenkinsfile`) with Maven `3.9.9`[cite: 3, 8]
* **Code Quality:** SonarQube[cite: 3]
* **Artifact Repository:** Sonatype Nexus[cite: 2, 3]
* **Application Server:** Apache Tomcat[cite: 3]
* **Container Registry:** Docker & Docker Hub (`benjaminpeter55/app`)[cite: 3, 6, 7]
* **Infrastructure:** AWS EC2[cite: 2]

## Required Jenkins Credentials

Configure the following credentials in **Manage Jenkins > Credentials**[cite: 2, 4]:

* `nexus-maven-settings` — Maven `settings.xml` secret file for Nexus authentication
* `tomcat-creds` — Username/password credentials for Tomcat Manager deployment
* `dockerhub-creds` — Docker Hub username (`benjaminpeter55`) and Personal Access Token (`DOCKERHUB_TOKEN`)[cite: 4, 6]
