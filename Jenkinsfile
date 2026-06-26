pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t nginx-demo .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker rm -f nginx-demo || true
                docker run -d --name nginx-demo -p 80:80 nginx-demo
                '''
            }
        }
    }
}
