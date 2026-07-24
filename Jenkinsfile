pipeline {
    agent any

    stages {
        
        stage('Build Docker Image') {
            steps {
                bat 'docker build -t shereenhasnain/jenkins-k8s-deployment:latest .'
            }
        }

        stage('Push Docker Image') {
            steps {
                bat 'docker push shereenhasnain/jenkins-k8s-deployment:latest'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat 'kubectl apply -f deployment.yaml'
                bat 'kubectl apply -f service.yaml'
            }
        }
    }
}