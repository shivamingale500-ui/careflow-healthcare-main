
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'careflow-backend'
        IMAGE_TAG = '1.0'
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '193131272475'
        ECR_REGISTRY = '193131272475.dkr.ecr.ap-south-1.amazonaws.com'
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
                    aws --version
                '''
            }
        }

        stage('AWS Authentication Test') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'careflow-aws-ecr'
                ]]) {
                    bat '''
                        aws sts get-caller-identity --region %AWS_REGION%

                        aws ecr describe-repositories ^
                          --region %AWS_REGION% ^
                          --repository-names careflow-backend careflow-frontend
                    '''
                }
            }
        }

        stage('Maven Build and Test') {
            steps {
                dir('backend') {
                    bat 'mvn clean verify'
                }
            }
        }

        stage('Backend Docker Build') {
            steps {
                dir('backend') {
                    bat 'docker build -t %IMAGE_NAME%:%IMAGE_TAG% .'
                }
            }
        }

        stage('Frontend Docker Build') {
            steps {
                bat 'docker build -t careflow-frontend:1.0 ./frontend'
            }
        }

        stage('Docker Verification') {
            steps {
                bat '''
                    docker images careflow-backend
                    docker images careflow-frontend
                '''
            }
        }

        stage('Automated Health Check') {
            steps {
                bat '''
                    curl.exe --fail --silent --show-error http://localhost:8083/api/health
                '''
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
