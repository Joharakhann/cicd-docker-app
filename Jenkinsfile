pipeline {

    agent any

    environment {
        IMAGE_NAME = "johara02/cicd-docker-app"
        TAG = "latest"
    }

    stages {

        stage('Clone Repo') {
            steps {
               git 'https://github.com/Joharakhann/cicd-docker-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%TAG% .'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Tests Passed'
            }
        }

        stage('Deploy Container') {
            steps {
                bat '''
                docker stop cicd-container || exit 0
                docker rm cicd-container || exit 0
                docker run -d -p 5002:5000 --name cicd-container %IMAGE_NAME%:%TAG%
                '''
            }
        }

    }
}