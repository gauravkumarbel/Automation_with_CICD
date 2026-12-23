
pipeline {
    agent any

    environment {
        APP_NAME = 'simple-devops'
        IMAGE_TAG = 'v1'
        DOCKER_IMAGE = 'simple-devops:v1'
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Environment') {
            steps {
                sh '''
                    echo "Checking Docker..."
                    docker --version
                    docker info

                    echo "Checking Kubernetes..."
                    kubectl version --client

                    echo "Checking Kind..."
                    kind version
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                    --platform linux/arm64 \
                    -t ${DOCKER_IMAGE} .
                '''
            }
        }

        stage('Docker Test') {
            steps {
                sh '''
                    docker image inspect ${DOCKER_IMAGE}
                '''
            }
        }

        stage('Load Image into Kind') {
            steps {
                sh '''
                    kind load docker-image ${DOCKER_IMAGE}
                '''
            }
        }

        stage('Kubernetes Deployment') {
            steps {
                sh '''
                    kubectl apply -f deployment.yaml
                    kubectl rollout status deployment/${APP_NAME}
                '''
            }
        }

        stage('Deployment Verification') {
            steps {
                sh '''
                    kubectl get pods
                    kubectl get services
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment successful!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}
