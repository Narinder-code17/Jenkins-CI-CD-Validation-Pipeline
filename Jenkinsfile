pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'

                bat '''
                    if not exist app\\index.html (
                        echo ERROR: Application file not found.
                        exit /b 1
                    )

                    echo Application build completed successfully.
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'

                bat '''
                    if exist app\\index.html (
                        echo TEST PASSED: Application file exists.
                    ) else (
                        echo TEST FAILED: Application file does not exist.
                        exit /b 1
                    )
                '''
            }
        }

        stage('Validation') {
            steps {
                echo 'Running validation checks...'

                bat '''
                    if exist app\\missing.html (
                        echo VALIDATION PASSED: Required application file is available.
                    ) else (
                        echo VALIDATION FAILED: Required application file is missing.
                        exit /b 1
                    )
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output for details.'
        }
    }
}