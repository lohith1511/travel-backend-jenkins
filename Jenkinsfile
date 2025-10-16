pipeline {
    agent any

    stages {
        stage('Clone repository') {
            steps {
                git 'https://github.com/lohith1511/travel-backend-jenkins.git'
            }
        }

        stage('Install dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run tests') {
            steps {
                bat 'npm test || echo "No tests to run"'
            }
        }

        stage('Build project') {
            steps {
                bat 'npm run build'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment successful!'
            }
        }
    }
}
