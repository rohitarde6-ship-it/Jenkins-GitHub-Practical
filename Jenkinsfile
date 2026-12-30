pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Connecting to GitHub Repository'

                checkout scm

                echo 'Source Code Pulled Successfully'
            }
        }

        stage('Build') {
            steps {
                echo 'Checking Python Installation'

                bat 'where python'

                bat 'python --version'
            }
        }

        stage('Execute') {
            steps {
                echo 'Running Python Application'

                bat 'python main.py'
            }
        }

        stage('Complete') {
            steps {
                echo 'Jenkins GitHub Integration Completed Successfully'
            }
        }
    }

    post {

        success {
            echo 'FINAL RESULT: BUILD SUCCESS'
        }

        failure {
            echo 'FINAL RESULT: BUILD FAILED'
        }
    }
}