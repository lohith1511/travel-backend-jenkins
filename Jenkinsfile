pipeline {
    agent any

    stages {
        stage('Clone repository') {
            steps {
                git branch: 'main', url: 'https://github.com/lohith1511/travel-backend-jenkins.git'
            }
        }

        stage('Build & Package') {
            steps {
                bat 'mvn clean package -DskipTests'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Starting Spring Boot backend...'
                bat 'java -jar target/travelmanagement-0.0.1-SNAPSHOT.jar'
            }
        }
    }

    post {
        success {
            echo '✅ Backend build & deployment successful!'
        }
        failure {
            echo '❌ Build failed — check console logs.'
        }
    }
}
