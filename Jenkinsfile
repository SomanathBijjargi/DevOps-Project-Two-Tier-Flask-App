pipeline{
    agent any
    stages{
        stage('clone code'){
            steps{
                git branch: 'main', url: 'https://github.com/SomanathBijjargi/DevOps-Project-Two-Tier-Flask-App.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-app:latest .'
            }
        }
        stage('deploy with docker compose'){
            steps{
                sh 'docker compose down || true'
                sh 'docker compose up -d'
            }
        }
    }
}
