pipeline {
  agent any
  environment {
    IMAGE_NAME = "miapp-nginx"
    IMAGE_TAG  = "build-${BUILD_NUMBER}"
    CONTAINER_NAME = "web1"
    HOST_PORT = "9090"
  }
  stages {
    stage('Checkout') {
      steps {
        checkout([$class: 'GitSCM',
          branches: [[name: '*/main']],
          userRemoteConfigs: [[url: 'git@github.com:Dannamo34/mi-lab-nginx.git', credentialsId: 'git-ssh-key']]
        ])
      }
    }
    stage('Build Docker image') {
      steps {
        sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
      }
    }
    stage('Run container') {
      steps {
        sh 'docker rm -f ${CONTAINER_NAME} || true'
        sh 'docker run -d --name ${CONTAINER_NAME} -p ${HOST_PORT}:80 --restart unless-stopped ${IMAGE_NAME}:${IMAGE_TAG}'
        sh 'sleep 3'
        sh 'curl -f http://localhost:${HOST_PORT}/ || (docker logs ${CONTAINER_NAME} && exit 1)'
      }
    }
  }
  post {
    always {
      sh 'docker ps'
    }
  }
}
