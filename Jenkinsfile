```groovy
pipeline {
    agent any

    stages {

        stage('Welcome') {
            steps {
                echo 'Starting Spring Petclinic CI/CD Pipeline'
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

        stage('Docker Push') {
            steps {
                echo 'Pushing Docker image to Docker Hub'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                        docker tag spring-petclinic:latest $DOCKER_USER/spring-petclinic:latest

                        docker push $DOCKER_USER/spring-petclinic:latest

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
```