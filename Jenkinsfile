
pipeline {

    agent any

    options {
        skipDefaultCheckout(true)
    }

    triggers {
        githubPush()
    }

    tools {
        jdk 'jdk21'
        maven 'maven3'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Unit Tests') {
            steps {
                bat 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar -Dsonar.scanner.skipJreProvisioning=true'
                }
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }
    }

    post {

        success {
            echo 'Build and SonarQube analysis completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            junit testResults: 'target/surefire-reports/*.xml',
                allowEmptyResults: true

            archiveArtifacts artifacts: 'target/*.jar',
                allowEmptyArchive: true
        }
    }
}
