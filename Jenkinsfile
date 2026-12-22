pipeline {
  agent any
  triggers { pollSCM('H/2 * * * *') }
  options { disableConcurrentBuilds() }
  environment {
    NAME = 'shopcalc-133'
    PORT = '8133'
    REG_NO = 'FA23-BSE-133'
  }
  stages {
    stage('Build') { steps { sh 'mvn -B clean compile' } }
    stage('Test') {
      steps { sh 'mvn -B test' }
      post { always { junit 'target/surefire-reports/*.xml' } }
    }
    stage('Package') {
      steps {
        sh 'mvn -B package -DskipTests'
        archiveArtifacts artifacts: 'target/shopcalc.jar'
      }
    }
    stage('Image') { steps { sh 'docker build -t $NAME:$BUILD_NUMBER .' } }
    stage('Approve') {
      steps { timeout(time: 10, unit: 'MINUTES') { input message: 'Deploy?' } }
    }
    stage('Deploy') {
      steps {
        sh '''
          docker rm -f $NAME || true
          docker run -d --name $NAME --restart unless-stopped -e REG_NO=$REG_NO -p $PORT:8080 $NAME:$BUILD_NUMBER
        '''
      }
    }
    stage('Smoke test') {
      steps {
        sh '''
          for pair in "5 48" "10 93"; do
            set -- $pair
            actual=$(curl -fsS --retry 10 --retry-delay 2 --retry-all-errors "http://localhost:$PORT/score?x=$1")
            echo "score($1)=$actual expected $2"
            [ "$actual" = "$2" ]
          done
        '''
      }
    }
  }
  post {
    success { echo "SUCCESS: build ${env.BUILD_NUMBER} deployed" }
    failure { echo "FAILURE: build ${env.BUILD_NUMBER}, check the failed stage" }
    always  { sh 'docker image prune -af' }
  }
}