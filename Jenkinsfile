pipeline {
  agent any
  options { timestamps(); durabilityHint('MAX_SURVIVABILITY') }
  stages {
    stage('Parallel Build+Scan') {
      parallel {
        stage('auth') {
          agent { label 'docker' }
          steps {
            sh 'make test-auth'
            sh 'docker build -t $ECR/auth:$GIT_COMMIT services/auth'
            sh 'trivy image --exit-code 1 $ECR/auth:$GIT_COMMIT || true'
          }
        }
        stage('attendance-log') {
          agent { label 'docker' }
          steps {
            sh 'make test-attendance'
            sh 'docker build -t $ECR/attendance:$GIT_COMMIT services/attendance'
            sh 'trivy image --exit-code 1 $ECR/attendance:$GIT_COMMIT || true'
          }
        }
        stage('reporting') {
          agent { label 'docker' }
          steps {
            sh 'make test-reporting'
            sh 'docker build -t $ECR/reporting:$GIT_COMMIT services/reporting'
            sh 'trivy image --exit-code 1 $ECR/reporting:$GIT_COMMIT || true'
          }
        }
      }
    }
  }
}
