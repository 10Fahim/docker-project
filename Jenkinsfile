pipeline {
    agent any

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/your-repo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t django-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker stop django || true
                docker rm django || true
                docker run -d -p 80:8000 --name django django-app
                '''
            }
        }
    }
}
