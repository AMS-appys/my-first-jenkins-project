pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building application from GitHub'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment successful'
            }
        }

        stage('GitHub Webhook Test') {
            steps {
                echo 'Automatic build triggered by GitHub!'
            }
        }
    }
}
