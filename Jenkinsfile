pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/SiddhantMisal/jenkins_project.git'
            }
        }

        stage('Build') {
            steps {
                echo "No compile step for static site/PHP, skipping build..."
            }
        }

        stage('Test') {
            steps {
                echo "Run automated tests here"
                // Example: sh 'php -l index.php'
            }
        }

        stage('Deploy Locally') {
            steps {
                sh '''
                echo "Deploying to local folder..."
                rm -rf /var/www/html/myproject/*
                cp -r * /var/www/html/myproject/
                '''
            }
        }
    }
}
