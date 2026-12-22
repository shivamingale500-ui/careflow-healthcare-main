pipeline {
    agent any

    environment {
        IMAGE_NAME = 'careflow-backend'
        IMAGE_TAG = '1.0'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'feature/devops-setup',
                    url: 'https://github.com/shivamingale500-ui/careflow-healthcare-main.git'
            }
        }

        stage('Verify Tools') {
            steps {
                bat '''
                    java -version
                    mvn -version
                    docker --version
                '''
            }
        }

        stage('Maven Build and Test') {
            steps {
                dir('backend') {
                    bat 'mvn clean verify'
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    bat 'docker build -t %IMAGE_NAME%:%IMAGE_TAG% .'
                }
            }
        }

        stage('Docker Verification') {
            steps {
                bat 'docker images %IMAGE_NAME%'
            }
        }

        stage('Automated Health Check') {
            steps {
                bat 'curl.exe --fail --silent --show-error http://localhost:8083/api/health'
            }
        }
    }

    post {
        success {
            echo 'CareFlow CI Pipeline completed successfully!'
        }
        failure {
            echo 'CareFlow CI Pipeline failed. Check the console output.'
        }
        always {
            echo 'CareFlow CI Pipeline execution finished.'
        }
    }
}
