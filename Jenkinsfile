pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build') {
      steps {
        echo "Building..."
        // For Java/Maven: sh 'mvn -B -DskipTests package'
      }
    }
    stage('Test') {
      steps {
        echo "Testing..."
        // e.g. sh 'mvn test'
      }
      post {
        always {
          // publish test results if any
          junit '**/target/surefire-reports/*.xml'
        }
      }
    }
    stage('Archive') {
      steps {
        archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
      }
    }
  }
  post {
    success { echo 'SUCCESS' }
    failure { echo 'FAILED' }
  }
}
