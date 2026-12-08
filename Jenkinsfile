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
      steps { dir('backend') { sh 'mvn clean compile' } }
    }
    stage('Tests') {
      environment {
        SPRING_DATASOURCE_URL      = 'jdbc:mysql://localhost:3307/testdb?createDatabaseIfNotExist=true'
        SPRING_DATASOURCE_USERNAME = 'root'
        SPRING_DATASOURCE_PASSWORD = 'root'
      }
      steps { dir('backend') { sh 'mvn test' } }
    }
    stage('SonarQube') {
      steps {
        dir('backend') {
          withSonarQubeEnv('sonarqube') {
            sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
          }
        }
      }
    }
    stage('Quality Gate') {
      steps {
        dir('backend') {
          withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
            sh '''
              CE_URL=$(grep ceTaskUrl target/sonar/report-task.txt | cut -d= -f2-)
              for i in $(seq 1 30); do
                STATUS=$(curl -s -u "$SONAR_TOKEN:" "$CE_URL" | grep -o '"status":"[A-Z_]*"' | head -1 | cut -d'"' -f4)
                echo "Analyse SonarQube : $STATUS"
                [ "$STATUS" = "SUCCESS" ] && break
                [ "$STATUS" = "FAILED" ] && exit 1
                sleep 5
              done
              [ "$STATUS" = "SUCCESS" ] || { echo "Timeout analyse SonarQube"; exit 1; }
              ANALYSIS_ID=$(curl -s -u "$SONAR_TOKEN:" "$CE_URL" | grep -o '"analysisId":"[^"]*"' | cut -d'"' -f4)
              QG=$(curl -s -u "$SONAR_TOKEN:" "http://localhost:9000/api/qualitygates/project_status?analysisId=$ANALYSIS_ID" | grep -o '"status":"[A-Z]*"' | head -1 | cut -d'"' -f4)
              echo "Quality Gate : $QG"
              [ "$QG" = "OK" ]
            '''
          }
        }
      }
    }
    stage('Package') {
      steps { dir('backend') { sh 'mvn package -DskipTests' } }
    }
    stage('Création image Docker') {
      steps { dir('backend') { sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .' } }
    }
    stage('Push image Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker push $IMAGE:$BUILD_NUMBER'
          sh 'docker push $IMAGE:latest'
        }
      }
    }
  }
  post {
    always { sh 'docker logout || true' }
  }
}
