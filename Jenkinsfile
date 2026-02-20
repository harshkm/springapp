pipeline {
  agent {
    kubernetes {
      yaml """
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: maven
    image: maven:3.9.9-eclipse-temurin-17
    command:
    - cat
    tty: true
  - name: docker
    image: docker:24
    command:
    - cat
    tty: true
    securityContext:
      privileged: true
"""
    }
  }

  environment {
    IMAGE = "harshkumar/spring-app:${BUILD_NUMBER}"
  }

  stages {

    stage('Checkout') {
      steps {
        git 'https://github.com/YOUR_USERNAME/spring-app.git'
      }
    }

    stage('Build') {
      steps {
        container('maven') {
          sh 'mvn clean package'
        }
      }
    }

    stage('Docker Build') {
      steps {
        container('docker') {
          sh 'docker build -t $IMAGE .'
        }
      }
    }

    stage('Push Image') {
      steps {
        container('docker') {
          withCredentials([usernamePassword(
              credentialsId: 'docker-creds',
              usernameVariable: 'USER',
              passwordVariable: 'PASS'
          )]) {
            sh '''
              echo $PASS | docker login -u $USER --password-stdin
              docker push $IMAGE
            '''
          }
        }
      }
    }

    stage('Deploy') {
      steps {
        sh 'kubectl set image deployment/spring-app spring-app=$IMAGE --record || kubectl apply -f k8s/deployment.yaml'
      }
    }
  }
}
