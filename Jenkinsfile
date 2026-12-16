pipeline {
    agent any

    environment {
        IMAGE_NAME = "my-jenkins-python-app"
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Test') {
            steps {
                echo 'Запускаем модульные тесты внутри контейнера Python...'
                sh 'docker run --rm -v "$WORKSPACE":/app -w /app python:3.11-slim python test_app.py'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Собираем образ ${IMAGE_NAME}:${IMAGE_TAG}..."
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Verify Image') {
            steps {
                echo 'Проверяем работу собранного контейнера...'
                sh 'docker run --rm ${IMAGE_NAME}:${IMAGE_TAG}'
            }
        }
    }

    post {
        always {
            echo 'Очищаем старые dangling-образы...'
            sh 'docker image prune -f'
        }
    }
}
