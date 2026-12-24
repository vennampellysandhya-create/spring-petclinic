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
stage('Kubernetes Deploy') {
    steps {
        echo 'Deploying Spring Petclinic to Kubernetes'

        sh '''
            kubectl apply -f spring-petclinic-deployment.yaml
            kubectl apply -f service.yaml

            kubectl rollout restart deployment/spring-petclinic
            kubectl rollout status deployment/spring-petclinic --timeout=180s

            kubectl get pods
            kubectl get services
        '''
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