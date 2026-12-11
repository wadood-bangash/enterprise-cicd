pipeline {
    agent any 
    environment {
        IMAGE = "cicd-app"
        TAG = "${BUILD_NUMBER}"
    }
    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }
    stages {
        stage('checkout'){
            steps { checkout scm }
        }
        stage('Test'){
            steps {
                sh '''
                  cd app
                  python3 -m venv /temp/venv
                  . /tmp/venv/bin/activate
                  pip install-q -r requirements.txt pytest
                  pytest -q
                '''
            }
        }
        stage('Build Image'){
            steps {
                sh 'docker build -t ${IMAGE}:${TAG} app/'
            }
        }
        stage('Smoke Test'){
            steps {
                sh ''' 
                  docker run -d --naem smoke-${BUILD_NUMBER} ${IMAGE}:${TAG}
                  sleep 5
                  docker exec smoke-${BUILD_NUMBER} python -c "import urllib.request:  print(urllib.request.urlopen('http://localhost:5000/health').read())"
                '''
            }
        }
    }
    post {
        always{
            sh 'docker rm -f smoke-${BUILD_NUMBER} || true'
        }
    }
}
