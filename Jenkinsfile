
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking GitHub repository'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Python Application'
                bat 'python app.py'
            }
        }

        stage('Complete') {
            steps {
                echo 'Poll SCM Build Completed Successfully!'
            }
        }
    }
}
