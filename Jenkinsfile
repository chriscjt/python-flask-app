///Groovy

pipeline{

  agent {label 'jenkinsagent'} 
    
  stages { 
    stage('Build & Tag Dockerfile') {
		  steps {
                //sh "docker build --rm -t faizalyusuf/flask-app:${env.BUILD_NUMBER} ."
                sh "docker run hello-world"
            }   
  }//end stages  
  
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
}
