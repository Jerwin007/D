app.py
print("App running")

Dockerfile

FROM python:3.11
WORKDIR /app
COPY . .
CMD ["python","app.py"]


jenkinsfile


pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'docker build -t myapp .'
      }
    }
    stage('Run') {
      steps {
        sh 'docker run -d -p 5000:5000 myapp'
      }
    }
  }
}

command
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins-data:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts

docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

use this password in http://localhost:8080
