pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/varunp100288/notes-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t notes-app:latest .'
            }
        }
    }

    post {
        success {
            echo 'Build stage completed successfully.'
        }
        failure {
            echo 'Pipeline failed.'
        }
    }
}
