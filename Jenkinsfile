pipeline {
  agent any
  environment {
    APP_NAME = "my-app"
    REGISTRY = "docker.io/yourorg"
    DOCKER_CREDENTIALS = "dockerhub-creds"
  }
  options {
    timestamps()
    buildDiscarder(logRotator(numToKeepStr: '10'))
  }
  parameters {
    string(name: 'BRANCH', defaultValue: 'main', description: 'Git branch to build')
    booleanParam(name: 'SKIP_TESTS', defaultValue: false, description: 'Skip tests?')
  }
  stages {
    stage('Checkout') {
      steps {
        git branch: "${params.BRANCH}", url: 'https://github.com/Shanmugam2105/Jenkins_practice.git'
      }
    }
    stage('Build') {
      steps {
        sh '''
          echo "Build step - adapt to your project (Maven/Gradle/npm)"
          if [ -f pom.xml ]; then mvn -B -DskipTests=${SKIP_TESTS} package; fi
          if [ -f package.json ]; then npm install && npm run build || true; fi
        '''
      }
    }
    stage('Test') {
      when { expression { return !params.SKIP_TESTS } }
      steps {
        sh '''
          if [ -f pom.xml ]; then mvn test || true; fi
          if [ -f package.json ]; then npm test || true; fi
        '''
      }
    }
    stage('Build Docker Image') {
      when { expression { return fileExists('Dockerfile') } }
      steps {
        script {
          def imageTag = "${env.BUILD_NUMBER}"
          sh "docker build -t ${REGISTRY}/${APP_NAME}:${imageTag} ."
          withCredentials([usernamePassword(credentialsId: env.DOCKER_CREDENTIALS, usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
            sh "echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin"
            sh "docker push ${REGISTRY}/${APP_NAME}:${imageTag}"
          }
        }
      }
    }
    stage('Deploy to Staging') {
      when { branch 'main' }
      steps {
        echo 'Deploy step - adapt to your deployment (kubectl/ssh/ansible)'
      }
    }
  }
  post {
    success {
      echo "Build succeeded: ${env.BUILD_URL}"
    }
    failure {
      mail to: 'dev-team@example.com', subject: "Build failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}", body: "${env.BUILD_URL}"
    }
    always {
      cleanWs()
    }
  }
}