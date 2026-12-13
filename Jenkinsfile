pipeline {
    agent any

    tools {
        maven 'Maven-3.9.9'
    }

    stages {
        stage('Clone') {
            steps {
                git branch: 'master', url: 'https://github.com/suffixscope/maven-web-app.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package'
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
