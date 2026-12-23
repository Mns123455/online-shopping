```groovy
pipeline {
    agent any

    environment {
        KUBECONFIG = 'C:\\Users\\K.Premchand\\.kube\\config'
    }

    stages {
        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t online-shopping:v1 .'
            }
        }

        stage('Docker Image Check') {
            steps {
                bat 'docker images online-shopping'
            }
        }

        stage('Kubernetes Deployment') {
            steps {
                bat 'kubectl config current-context'
                bat 'kubectl apply -f kubernetes/deployment.yaml'
                bat 'kubectl apply -f kubernetes/service.yaml'
            }
        }

        stage('Verify Deployment') {
            steps {
                bat 'kubectl rollout status deployment/online-shopping'
                bat 'kubectl get pods'
                bat 'kubectl get services'
            }
        }
    }
}
```