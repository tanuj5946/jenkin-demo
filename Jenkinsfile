
pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code is available in the Jenkins workspace.'
                bat 'git --version'
            }
        }

        stage('Validate Files') {
            steps {
                bat '''
                    if not exist index.html exit /b 1
                    if not exist style.css exit /b 1
                    echo Both required files exist.
                '''
            }
        }

        stage('Validate HTML and CSS') {
            steps {
                bat '''
                    findstr /i /c:"<html" index.html
                    if errorlevel 1 exit /b 1

                    findstr /i /c:"</html>" index.html
                    if errorlevel 1 exit /b 1

                    findstr /i /c:"style.css" index.html
                    if errorlevel 1 exit /b 1

                    findstr /i /c:"body" style.css
                    if errorlevel 1 exit /b 1

                    echo Basic HTML and CSS checks passed.
                '''
            }
        }

        stage('Deploy Website') {
            steps {
                bat '''
                    if not exist C:\\jenkins-site mkdir C:\\jenkins-site
                    copy /Y index.html C:\\jenkins-site\\index.html
                    if errorlevel 1 exit /b 1
                    copy /Y style.css C:\\jenkins-site\\style.css
                    if errorlevel 1 exit /b 1
                    echo Website deployed to C:\\jenkins-site
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the Console Output.'
        }
    }
}
