pipeline {
    agent any

    environment {
        DOCKER_USER = "your-dockerhub-username"
        IMAGE_BACKEND = "${DOCKER_USER}/backend"
        IMAGE_FRONTEND = "${DOCKER_USER}/frontend"
    }

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/saksham7604/TO_DO_PROJECT_UPDATE.git'
            }
        }

        stage('Build Backend Image') {
            steps {
                sh 'docker build -t $IMAGE_BACKEND:latest -f Dockerfile.backend .'
            }
        }

        stage('Build Frontend Image') {
            steps {
                sh 'docker build -t $IMAGE_FRONTEND:latest -f Dockerfile.frontend .'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-creds',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                }
            }
        }

        stage('Push Images') {
            steps {
                sh 'docker push $IMAGE_BACKEND:latest'
                sh 'docker push $IMAGE_FRONTEND:latest'
            }
        }

        stage('Deploy to K8s') {
            steps {
                sh 'kubectl apply -f k8s/'
            }
        }
    }
}
