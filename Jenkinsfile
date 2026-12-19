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

        stage('Use Secret Safely') {
            steps {
                withCredentials([string(credentialsId: 'demo-api-token', variable: 'API_TOKEN')]) {
                    sh '''
                        echo "Проверка маскирования в логе: $API_TOKEN"
                        echo "Длина секрета (символов): ${#API_TOKEN}"
                    '''
                }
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
