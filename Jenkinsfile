pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code Checked Out'
            }
        }

        stage('Build') {
            steps {
                sh 'cat app.txt'
            }
        }

        stage('Test') {
            steps {
                sh 'echo Running Tests'
            }
        }

        stage('Deploy') {
            steps {
                sh 'echo Deploy Successful'
            }
        }
    }
}
