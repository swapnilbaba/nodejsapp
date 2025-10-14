pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                echo "Cloning repo..."
                checkout scm
            }
        }

        stage('Deploy to Nginx') {
            steps {
                echo "Deploying updated code to Nginx server..."
                // Here we will later add SSH commands to copy files
            }
        }
    }

    post {
        success {
            echo "Deployment completed successfully!"
        }
        failure {
            echo "Deployment failed!"
        }
    }
}

