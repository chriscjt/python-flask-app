pipeline {
  agent { label 'jenkinsagent' }

  options {
    timestamps()
    durabilityHint('PERFORMANCE_OPTIMIZED')
  }

  environment {
    DOCKER_BUILDKIT = '1'
  }

  stages {
    stage('Build & Tag Dockerfile') {
      steps {
        // Sanity check: ensure Docker is reachable and can run containers
        sh '''
          set -euxo pipefail
          docker version
          docker run --rm hello-world
        '''
        // To actually build/tag your image, uncomment and adjust:
        // sh "docker build --rm -t faizalyusuf/flask-app:${env.BUILD_NUMBER} ."
      }
    }

    /*
    stage('Push to Dockerhub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                          usernameVariable: 'DOCKER_USERNAME',
                                          passwordVariable: 'DOCKER_PASSWORD')]) {
          sh '''
            set -euxo pipefail
            echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
            docker push faizalyusuf/flask-app:${BUILD_NUMBER}
            docker tag faizalyusuf/flask-app:${BUILD_NUMBER} faizalyusuf/flask-app:latest
            docker push faizalyusuf/flask-app:latest
          '''
        }
      }
    }

    stage('Deploy to AKS') {
      steps {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG_FILE')]) {
          sh '''
            set -euxo pipefail
            mkdir -p "$HOME/.kube"
            cp "$KUBECONFIG_FILE" "$HOME/.kube/config"
            kubectl set image deployment/flask-app-deployment \
              flask-app=faizalyusuf/flask-app:${BUILD_NUMBER} --record
            kubectl rollout status deployment/flask-app-deployment
          '''
        }
      }
    }
    */
  } // end stages

  post {
    success {
      script {
        try {
          slackSend(
            color: 'good',
            message: "✅ Build Successful: ${env.JOB_NAME} #${env.BUILD_NUMBER} (<${env.BUILD_URL}|Open>)",
            channel: '#jenkins-builds',
            tokenCredentialId: 'slack-token'
          )
        } catch (err) {
          echo "Failed to send Slack notification: ${err}"
        }
      }
    }
    failure {
      script {
        try {
          slackSend(
            color: 'danger',
            message: "❌ Build Failed: ${env.JOB_NAME} #${env.BUILD_NUMBER} (<${env.BUILD_URL}|Open>)",
            channel: '#jenkins-builds',
            tokenCredentialId: 'slack-token'
          )
        } catch (err) {
          echo "Failed to send Slack notification: ${err}"
        }
      }
    }
    always {
      cleanWs()
    }
  }
}
