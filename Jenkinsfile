// Jenkinsfile
pipeline {
    agent { label 'devops-agent' }
    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/Aditikulkarni2024/devops-project.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t myapp:latest .'
            }
        }
    }
}
