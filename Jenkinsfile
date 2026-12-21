pipeline {
  agent { label 'golang' }
  options { timestamps(); timeout(time: 10, unit: 'MINUTES') }
  stages {
    stage('Vet & Test') {
      steps { container('golang') { sh 'go version && go vet ./... && go test -v ./...' } }
    }
    stage('Build') {
      steps { container('golang') { sh 'go build -v ./...' } }
    }
  }
}
