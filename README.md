# Automated Java Web App Deployment with Jenkins

This project sets up a continuous integration and delivery pipeline on an AWS EC2 server for `01-maven-web-app`. Whenever the pipeline runs, it packages the Java WAR file, scans code quality, stores the artifact in Nexus, deploys it to Tomcat, and pushes a Docker image to Docker Hub[cite: 2, 3, 6].

## Quick Reference

| Item | Details |
| --- | --- |
| Source Repo | `benjamin5581/maven-web-app` (`master` branch)[cite: 2, 3] |
| App Package | `org.scopeindia:01-maven-web-app:3.0-RELEASE`[cite: 2] |
| WAR File | `target/maven-web-app.war`[cite: 2, 3] |
| Tomcat App Path | `/maven-web-app`[cite: 2, 3] |
| Docker Image | `benjaminpeter55/app:latest`[cite: 3, 6] |

## Where Each Service Runs

Everything runs on a single AWS EC2 instance[cite: 2]:

* **Jenkins:** Runs on port `8080` and orchestrates the pipeline[cite: 1, 2]
* **SonarQube:** Runs on port `9000` and checks code quality[cite: 2]
* **Sonatype Nexus:** Runs on port `8081` and stores release artifacts in `maven-releases`[cite: 2, 3]
* **Apache Tomcat:** Runs on port `8090` and hosts the `/maven-web-app` WAR deployment[cite: 2, 3]
* **Docker:** Builds the container image and pushes it to Docker Hub[cite: 3, 6, 7]

## How to Set It Up

1. **Launch and Open EC2 Ports:** Start an EC2 instance with SSH access, open port `8080` for Jenkins, and open ports `9000`, `8081`, and `8090` if you need browser access to those services[cite: 1, 2].
2. **Install Core Tools:** Set up Java, Jenkins, Maven (`Maven-3.9.9`), and Docker on the server, and allow the `jenkins` user to run Docker commands[cite: 2, 3].
3. **Start SonarQube and Nexus:** Run SonarQube on port `9000` and Nexus on port `8081` with persistent volumes, then create the `maven-releases` repository in Nexus[cite: 2, 3].
4. **Enable Tomcat Deployments:** Add a deployment user with the `manager-script` role in `tomcat-users.xml` with `640` permissions (`root:tomcat`) and restart Tomcat[cite: 3].
5. **Add Tools and Credentials in Jenkins:** Register Maven (`Maven-3.9.9`) and the `SonarQube` server (`http://localhost:9000`), then add these credentials:
   * `nexus-maven-settings` — Secret file (`settings.xml`) configured for Nexus server ID `nexus`
   * `tomcat-creds` — Username and password for Tomcat Manager
   * `dockerhub-creds` — Docker Hub username (`benjaminpeter55`) and password or Personal Access Token
   * SonarQube token — Token linked to your `SonarQube` server setup in Jenkins[cite: 3, 4, 5, 6]
6. **Run the `Jenkinsfile` Pipeline:** Keep the pipeline in `Jenkinsfile` on GitHub and run the job through these stages:
   * `Tool Install`
   * `clone repository`
   * `Maven Build`
   * `SonarQube Analysis`
   * `Quality Gate`
   * `Publish WAR to Nexus`
   * `Deploy WAR to Tomcat`
   * `Docker Build`
   * `Docker Push`[cite: 2, 3]

## How to Check That It Worked

* **Jenkins:** All stages finish green with a successful build[cite: 6].
* **SonarQube:** Analysis completes and the Quality Gate passes[cite: 2].
* **Nexus:** `01-maven-web-app-3.0-RELEASE.war` and its `pom.xml` appear inside `maven-releases`[cite: 2, 3].
* **Tomcat:** `/maven-web-app` loads with HTTP `200`[cite: 2, 3].
* **Docker Hub:** `benjaminpeter55/app` lists the new `latest` tag[cite: 3, 6].

## Good to Know

* The pipeline deploys the WAR file to Tomcat and pushes `benjaminpeter55/app:latest` to Docker Hub—it does not start a container from that image automatically[cite: 2, 3, 6].
* Keep secrets, tokens, `settings.xml`, and private keys out of your GitHub repository[cite: 3, 6].
