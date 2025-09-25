
pipeline{

  agent {label 'jenkinsagent'} 
    
  stages { 
    stage('Build & Tag Dockerfile') {
		  steps {
                //sh "docker build --rm -t faizalyusuf/flask-app:${env.BUILD_NUMBER} ."
                sh "docker run hello-world"
            }
		}
  /*  stage('Push to Dockerhub'){
        steps {
            withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                sh "echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin"
                sh "docker push faizalyusuf/flask-app:${env.BUILD_NUMBER}"
                sh "docker tag faizalyusuf/flask-app:${env.BUILD_NUMBER} faizalyusuf/flask-app:latest"
                sh "docker push faizalyusuf/flask-app:latest"
            }
        }
    }
    stage('Deploy to AKS'){
        steps {
            withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG_FILE')]) {
                sh 'mkdir -p $HOME/.kube'
                sh 'cp $KUBECONFIG_FILE $HOME/.kube/config'
                sh 'kubectl set image deployment flask-app-deployment flask-app=faizalyusuf/flask-app:${BUILD_NUMBER} --record'
                sh 'kubectl rollout status deployment flask-app-deployment'
            }
        }
      }*/   
  }/end stages  
  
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
}//end pipeline
