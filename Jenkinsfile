
pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        COMPOSE_FILE = 'compose.yml'
    }

    stages {

        stage('Build Docker Images') {
            steps {
                sh '''
                    docker compose -f ${COMPOSE_FILE} build
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker compose -f ${COMPOSE_FILE} up -d
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker compose -f ${COMPOSE_FILE} ps
                '''
            }
        }
    }

    post {
        success {
            echo 'Flipkart application deployed successfully!'
        }

        failure {
            echo 'Deployment failed. Check Jenkins console output.'
        }
    }
}
