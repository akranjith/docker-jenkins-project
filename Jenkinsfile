pipeline {
    agent any

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/akranjith/docker-jenkins-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t docker-jenkins-project .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 5000:5000 docker-jenkins-project'
            }
        }

    }
}
