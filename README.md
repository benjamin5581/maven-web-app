# Maven Web App CI/CD Pipeline

Automated build, code analysis, artifact publishing, Tomcat deployment, and Docker Hub push pipeline for `01-maven-web-app` using Jenkins on an AWS EC2 instance.

## Project Summary

| Detail | Value |
| --- | --- |
| GitHub Repository | `benjamin5581/maven-web-app` |
| Branch | `master` |
| Maven Coordinates | `org.scopeindia:01-maven-web-app:3.0-RELEASE` |
| WAR Artifact | `target/maven-web-app.war` |
| Tomcat Context Path | `/maven-web-app` |
| Docker Hub Image | `benjaminpeter55/app:latest` |

## Services & Ports on EC2

All pipeline components run on the same AWS EC2 host and communicate locally where appropriate:

* **Jenkins:** Port `8080`
* **SonarQube:** Port `9000`
* **Sonatype Nexus:** Port `8081` (`maven-releases` hosted repository)
* **Apache Tomcat:** Port `8090` (with `manager-script` user role enabled in `tomcat-users.xml`)
* **Docker:** Builds the application image from the workspace and pushes to Docker Hub

## Setup Overview

1. **Provision EC2 & Security Group:** Launch an EC2 instance with SSH enabled and open port `8080` for Jenkins (plus `9000`, `8081`, and `8090` if accessing UIs or endpoints externally).
2. **Install Runtime & CI/CD Tools:** Install Java, Jenkins, Maven (`Maven-3.9.9`), and Docker on the EC2 host, and ensure the `jenkins` user can run `docker` commands.
3. **Run SonarQube & Nexus:** Start SonarQube on port `9000` and Nexus on port `8081` with persistent storage, then create the `maven-releases` repository in Nexus.
4. **Configure Tomcat Manager:** Configure a deployment user with the `manager-script` role in `tomcat-users.xml` (`640` permissions, owned by `root:tomcat`) and restart Tomcat so Jenkins can deploy WAR files.
5. **Add Jenkins Credentials & Tools:** Register Maven `Maven-3.9.9` and the SonarQube server (`SonarQube` at `http://localhost:9000`), and add the required credentials in Jenkins:
   * `nexus-maven-settings` — Secret file (`settings.xml`) with server ID `nexus`
   * `tomcat-creds` — Username and password for Tomcat Manager deployment
   * `dockerhub-creds` — Username (`benjaminpeter55`) and password or Docker Hub Personal Access Token
   * SonarQube token — Token used by the `SonarQube` server configuration in Jenkins
6. **Run Pipeline from `Jenkinsfile`:** Store the pipeline definition in `Jenkinsfile` in the GitHub repository and run the job in Jenkins across these stages:
   * `Tool Install`
   * `clone repository`
   * `Maven Build`
   * `SonarQube Analysis`
   * `Quality Gate`
   * `Publish WAR to Nexus`
   * `Deploy WAR to Tomcat`
   * `Docker Build`
   * `Docker Push`

## Verification Checklist

* **Jenkins:** All pipeline stages complete with a successful build status.
* **SonarQube:** Project scan finishes and the Quality Gate passes.
* **Nexus:** `01-maven-web-app-3.0-RELEASE.war` and its `pom.xml` appear under `maven-releases`.
* **Tomcat:** `/maven-web-app` is deployed and responds with HTTP `200`.
* **Docker Hub:** `benjaminpeter55/app` shows the updated `latest` tag.

## Security & Scope Notes

* This pipeline builds and pushes `benjaminpeter55/app:latest` to Docker Hub and deploys the WAR to Tomcat, without starting a Docker container automatically.
* Never commit credentials, tokens, `settings.xml`, private keys, or sensitive environment details to GitHub.
```[cite: 1, 2, 3, 4, 5, 6, 7, 8]
