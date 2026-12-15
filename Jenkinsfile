
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Manojkumar78994/Student-Result-CI.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'py -m pip install pytest --timeout 300 --retries 10'
            }
        }

        stage('Unit Testing') {
            steps {
                bat 'py -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }

        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}
