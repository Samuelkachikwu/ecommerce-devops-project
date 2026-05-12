pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "samuel456/ecommerce-app:${v1.0.0}"
        DOCKER_LATEST = "samuel456/ecommerce-app:latest"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE -t $DOCKER_LATEST .'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'docker run --rm $DOCKER_IMAGE python manage.py test || true'
            }
        }

        stage('Login to DockerHub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh 'echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin'
                }
            }
        }

        stage('Push Image') {
            steps {
                sh '''
                    docker push $DOCKER_IMAGE
                    docker push $DOCKER_LATEST
                '''
            }
        }

        stage('Deploy to EC2') {
            steps {
                sh '''
                    docker stop ecommerce || true
                    docker rm ecommerce || true
                    docker pull $DOCKER_IMAGE
                    docker run -d \
                        -p 8080:8080 \
                        --name ecommerce \
                        --restart unless-stopped \
                        $DOCKER_IMAGE
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline succeeded. App running at http://$(curl -s ifconfig.me):8080"
        }
        failure {
            echo "❌ Pipeline failed."
        }
        always {
            sh 'docker image prune -f || true'
        }
    }
}