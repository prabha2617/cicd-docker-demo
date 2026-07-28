pipeline {
    agent any

    environment {
        IMAGE_NAME = "my-webapp"
        DEPLOY_SERVER = "ec2-user@<deploy-server-ip>"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/prabha2617/cicd-docker-demo.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }
        stage('Save & Transfer Image') {
            steps {
                sh 'docker save $IMAGE_NAME | gzip > image.tar.gz'
                sshagent(['deploy-server-key']) {
                    sh 'scp -o StrictHostKeyChecking=no image.tar.gz $DEPLOY_SERVER:/home/ec2-user/'
                }
            }
        }
        stage('Deploy') {
            steps {
                sshagent(['deploy-server-key']) {
                    sh '''
                    ssh -o StrictHostKeyChecking=no $DEPLOY_SERVER "
                      docker load < image.tar.gz &&
                      docker stop webapp || true &&
                      docker rm webapp || true &&
                      docker run -d --name webapp -p 80:80 $IMAGE_NAME
                    "
                    '''
                }
            }
        }
    }
}
