pipeline {
  agent any

  environment {
    DOCKERHUB_REPO = "junaidh1331/MyWebAppCIA2"  // your DockerHub repo name
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Docker Image') {
      steps {
        script {
          sh 'docker --version'
          sh 'docker build -t ${DOCKERHUB_REPO}:latest .'
        }
      }
    }

    stage('Login & Push to DockerHub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'docker-hub', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          sh '''
            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
            IMAGE_TAG=${DOCKERHUB_REPO}:${BUILD_NUMBER}
            docker tag ${DOCKERHUB_REPO}:latest $IMAGE_TAG
            docker push $IMAGE_TAG
            docker push ${DOCKERHUB_REPO}:latest || true
          '''
        }
      }
    }

    stage('Smoke Test Pushed Image') {
      steps {
        sh '''
          IMAGE_TAG=${DOCKERHUB_REPO}:${BUILD_NUMBER}
          docker run -d --name ci-smoke -p 8082:80 $IMAGE_TAG || exit 1
          sleep 3
          status=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8082 || echo 000)
          docker rm -f ci-smoke || true
          if [ "$status" != "200" ]; then
            echo "Smoke test failed - HTTP $status"
            exit 1
          fi
        '''
      }
    }
  }

  post {
    success { echo "Build+Push succeeded: ${DOCKERHUB_REPO}:${BUILD_NUMBER}" }
    failure { echo "Pipeline failed - check Console Output" }
  }
}
