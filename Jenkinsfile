pipeline {
    agent any

    tools {
        // Must match the exact Maven name configured in Jenkins -> Manage Jenkins -> Tools
        maven 'Maven-3.9'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Run JUnit Tests') {
            steps {
                bat 'mvn clean test'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                // Must match the SonarQube server name in Jenkins -> Manage Jenkins -> System
                withSonarQubeEnv('SonarQube-Server') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=SimpleCalculator1 -Dsonar.projectName="SimpleCalculator1"'
                }
            }
        }
    }
}
