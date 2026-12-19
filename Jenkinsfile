def notifyTelegram(String text) {
    withCredentials([
        string(credentialsId: 'tg-bot-token', variable: 'TG_TOKEN'),
        string(credentialsId: 'tg-chat-id', variable: 'TG_CHAT_ID')
    ]) {
        env.TG_TEXT = text
        sh '''
            curl -sS -X POST "https://api.telegram.org/bot${TG_TOKEN}/sendMessage" \
              --data-urlencode "chat_id=${TG_CHAT_ID}" \
              --data-urlencode "parse_mode=HTML" \
              --data-urlencode "text=${TG_TEXT}" > /dev/null
        '''
    }
}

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
    }

    post {
        success {
            script {
                notifyTelegram("<b>SUCCESS</b>: ${env.JOB_NAME} #${env.BUILD_NUMBER}\n${env.BUILD_URL}")
            }
        }
        failure {
            script {
                notifyTelegram("<b>FAILURE</b>: ${env.JOB_NAME} #${env.BUILD_NUMBER}\n${env.BUILD_URL}")
            }
        }
        always {
            sh 'docker image prune -f'
        }
    }
}
