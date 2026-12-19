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

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        FULL_IMAGE="${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
                        echo "Целевой образ: $FULL_IMAGE"
                        echo "Проверка маскирования пароля: $DOCKER_PASS"
                        docker tag "${IMAGE_NAME}:${IMAGE_TAG}" "$FULL_IMAGE"

                        # Раскомментируйте для реальной отправки в Docker Hub:
                        # printf '%s\n' "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        # docker push "$FULL_IMAGE"
                    '''
                }
            }
        }
    }

    post {
        always {
            echo 'Выходим из реестра и очищаем старые dangling-образы...'
            sh 'docker logout || true'
            sh 'docker image prune -f'
        }
    }
}
