pipeline {
    agent any

    tools {
        maven 'Maven-3'
        dockerTool 'Docker'
    }

    environment {
        DOCKER_IMAGE = "zayidkhan/jenkins-docker-demo"
        IMAGE_TAG = "build-${BUILD_NUMBER}"
        PATH = "${tool 'Maven-3'}\\bin;${tool 'Docker'}\\bin;${tool 'Docker'};${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/MrZayidKhan/maven-github/'
            }
        }

        stage('Application Build') {
            steps {
                echo 'Building Java application...'
                bat 'mvn clean package'
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t %DOCKER_IMAGE%:%IMAGE_TAG% .'
            }
        }

        stage('Docker Image Tagging') {
            steps {
                bat '''
                    docker tag %DOCKER_IMAGE%:%IMAGE_TAG% %DOCKER_IMAGE%:latest
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        echo %DOCKER_PASSWORD%| docker login -u %DOCKER_USERNAME% --password-stdin
                        docker push %DOCKER_IMAGE%:%IMAGE_TAG%
                        docker push %DOCKER_IMAGE%:latest
                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Docker image successfully pushed to Docker Hub!'
        }
        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }
    }
}
