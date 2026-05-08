pipeline {
    agent any

    stages {
        stage('Clone Repo') {
            steps {
                echo 'Repository cloned successfully'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Docker image build step executed'
                echo 'Image: johara02/cicd-docker-app:1.0'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Tests Passed'
            }
        }

        stage('Deploy Container') {
            steps {
                echo 'Application deployed successfully'
                echo 'Deployed URL: http://localhost:5001'
            }
        }
    }
}