pipeline {
    agent any

    environment {
        // Remplacez par votre nom d'utilisateur Docker Hub
        DOCKERHUB_USER = 'meryemaitt'
    }

    stages {
        stage('Login Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    echo "Logging in to Docker Hub"
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                }
            }
        }

        stage('Pull Latest Images') {
            steps {
                echo "Récupération des dernières images depuis Docker Hub..."
                sh 'docker compose pull'
            }
        }

        stage('Deploy Stack') {
            steps {
                echo "Déploiement de la stack avec Docker Compose..."
                sh 'docker compose up -d --remove-orphans'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker compose ps'
            }
        }
    }

    post {
        success {
            echo "Déploiement global réussi !"
        }
        failure {
            echo "Échec du déploiement !"
        }
    }
}
