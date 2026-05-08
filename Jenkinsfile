pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Code checked out from GitHub'
            }
        }
        stage('Build') {
            steps {
                sh 'docker build -t course-work:latest .'
            }
        }
        stage('Test') {
            steps {
                sh 'docker images | grep course-work'
                echo 'Image built successfully - Test passed!'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker stop course-work || true'
                sh 'docker rm course-work || true'
                sh 'docker run -d --name course-work -p 80:80 course-work:latest'
            }
        }
    }
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}