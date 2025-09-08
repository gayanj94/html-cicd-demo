pipeline {
    agent any
    
    environment {
        DOCKER_HUB_REPO = 'gayanj94/html-cicd-demo'
        DOCKER_TAG = "${BUILD_NUMBER}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build Docker Image') {
            steps {
                script {
                    echo 'Building Docker image...'
                    sh "docker build -t ${DOCKER_HUB_REPO}:${DOCKER_TAG} ."
                    sh "docker tag ${DOCKER_HUB_REPO}:${DOCKER_TAG} ${DOCKER_HUB_REPO}:latest"
                }
            }
        }
        
        stage('Push to Docker Hub') {
            steps {
                script {
                    echo 'Pushing to Docker Hub...'
                    withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                        sh 'docker login -u $DOCKER_USERNAME -p $DOCKER_PASSWORD'
                        sh "docker push ${DOCKER_HUB_REPO}:${DOCKER_TAG}"
                        sh "docker push ${DOCKER_HUB_REPO}:latest"
                    }
                }
            }
        }
        
        stage('Deploy to Kubernetes') {
            steps {
                script {
                    echo 'Deploying to Kubernetes...'
                    sh "sed -i 's|gayanj94/html-cicd-demo:latest|${DOCKER_HUB_REPO}:${DOCKER_TAG}|g' k8s-deployment.yaml"
                    sh 'kubectl apply -f k8s-deployment.yaml'
                    sh 'kubectl rollout status deployment/html-cicd-demo'
                    echo 'Deployment completed!'
                }
            }
        }
    }
    
    post {
        always {
            sh "docker rmi ${DOCKER_HUB_REPO}:${DOCKER_TAG} || true"
            sh "docker rmi ${DOCKER_HUB_REPO}:latest || true"
        }
        success {
            echo '🎉 Pipeline succeeded! HTML app deployed to Kubernetes.'
        }
        failure {
            echo '❌ Pipeline failed. Check the logs above.'
        }
    }
}
