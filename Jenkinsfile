pipeline {
    agent any

    stages {
        stage('Welcome') {
            steps {
                echo 'Hello! Jenkins pipeline is working.'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Spring Petclinic application'
                sh './mvnw clean package'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t spring-petclinic:latest .'
            }
        }
    }
}