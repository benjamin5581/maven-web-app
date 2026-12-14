pipeline {
    agent any

    tools {
        maven 'Maven-3.9.9'
    }

    stages {
        stage('Clone') {
            steps {
                git branch: 'master', url: 'https://github.com/benjamin5581/maven-web-app'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('SonarQube Analysis') {
        steps {
            withSonarQubeEnv('SonarQube') {
                sh '''
                    mvn sonar:sonar \
                      -Dsonar.projectKey=maven-web-app \
                      -Dsonar.projectName='maven-web-app'
                '''
            }
        }
    }
    stage('Quality Gate') {
        steps {
            timeout(time: 3, unit: 'MINUTES') {
                waitForQualityGate abortPipeline: true
            }
        }
    }
        stage('Docker Build') {
            steps {
                sh 'docker build -t maven-web-app .'
            }
        }
        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f maven-web-app-test || true
                    docker run -d --name maven-web-app-test -p 8081:8080 maven-web-app
                '''
            }
        }
    }
}
