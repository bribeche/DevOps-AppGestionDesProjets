pipeline {
  agent any
  environment {
    IMAGE = 'bribeche12/studentmang-app'
  }
  stages {
    stage('Checkout') {
      steps { git branch: 'main', url: 'https://github.com/bribeche/DevOps-AppGestionDesProjets.git' }
    }
    stage('Build') {
      steps { dir('backend') { sh 'mvn clean package -DskipTests' } }
    }
    stage('Création image Docker') {
      steps { dir('backend') { sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .' } }}
    }
    stage('Push image Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker push $IMAGE:latest'
          sh 'docker push $IMAGE:$BUILD_NUMBER'
        }
      }
    }
  }
  post {
    always { sh 'docker logout || true' }
  }
}
