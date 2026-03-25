pipeline {
    agent any

    environment {
        IMAGE_NAME = "notes-app"
        IMAGE_TAG = "latest"
        CONTAINER_NAME = "notes-app-test"
    }

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Django Check') {
            steps {
                sh '''
                docker run --rm \
                  -e SECRET_KEY=testsecret \
                  -e DEBUG=True \
                  -e ALLOWED_HOSTS=* \
                  ${IMAGE_NAME}:${IMAGE_TAG} \
                  python manage.py check
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                docker rm -f ${CONTAINER_NAME} || true

                docker run -d --name ${CONTAINER_NAME} -p 8001:8000 \
                  -e SECRET_KEY=testsecret \
                  -e DEBUG=True \
                  -e ALLOWED_HOSTS=* \
                  ${IMAGE_NAME}:${IMAGE_TAG}

                sleep 15
                curl -f http://localhost:8001 || (docker logs ${CONTAINER_NAME} && exit 1)
                '''
            }
        }
    }

    post {
        always {
            sh '''
            docker logs ${CONTAINER_NAME} || true
            docker rm -f ${CONTAINER_NAME} || true
            '''
        }
        success {
            echo 'Pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed.'
        }
    }
}