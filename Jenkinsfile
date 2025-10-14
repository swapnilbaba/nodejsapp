pipeline {
    agent any

    environment {
        REMOTE_USER = "root"                  // or your deployer user
        REMOTE_HOST = "15.206.2.160"    // replace with your AWS server IP
        REMOTE_DIR  = "/var/www/html"
    }

    stages {
        stage('Clone Repository') {
            steps {
                echo "Cloning GitHub repo..."
                checkout scm
            }
        }

        stage('Deploy to Nginx') {
            steps {
                echo "Deploying updated files to AWS Nginx..."
                sshagent(['5c51b431-2058-49a2-8de3-7e10589192fc']) {  // replace with your Jenkins SSH credential ID
                    // copy all files to remote server
                    sh """
                        rsync -avz --delete -e "ssh -o StrictHostKeyChecking=no" ./ ${REMOTE_USER}@${REMOTE_HOST}:${REMOTE_DIR}/
                        ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${REMOTE_HOST} "sudo systemctl restart nginx"
                    """
                }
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

