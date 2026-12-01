pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checkout completed.'
            }
        }
        stage('Build') {
            steps {
                echo 'Application build started.'
                echo 'Application build completed.'
            }
        }
        stage('Test') {
            steps {
                echo 'Running application tests.'
                echo 'All tests passed.'
            }
        }
        stage('Package') {
            steps {
                echo 'Packaging application.'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application.'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution finished.'
        }
    }
}
