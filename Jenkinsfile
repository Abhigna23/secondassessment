
pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {
        stage('Git Checkout') {
            steps {
                checkout scm
                echo 'GitHub source downloaded'
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn clean verify'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL'
        }
        failure {
            echo 'BUILD FAILED'
        }
    }
}

