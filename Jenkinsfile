FROM python:3.11-slim
WORKDIR /app
COPY app.py test_app.py ./
CMD ["python", "app.py"]
EOF

cat << 'EOF' > Jenkinsfile
pipeline {
    agent any

    environment {
        IMAGE_NAME = "my-jenkins-python-app"
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Build Docker Image') {
            steps {
                echo "Собираем образ ${IMAGE_NAME}:${IMAGE_TAG}..."
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Test') {
            steps {
                echo 'Запускаем модульные тесты внутри собранного образа...'
                sh 'docker run --rm ${IMAGE_NAME}:${IMAGE_TAG} python test_app.py'
            }
        }

        stage('Verify Image') {
            steps {
                echo 'Проверяем основной запуск приложения...'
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
