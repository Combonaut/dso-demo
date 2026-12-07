pipeline {
  agent {
    kubernetes {
        yamlFile 'build-agent.yaml'
    }
}
  stages {
    stage('Build') {
      parallel {
        stage('Compile') {
          steps {
            container('maven') {
              sh 'mvn compile'
            }
          }
        }
      }
    }
    stage('Test') {
      parallel {
        stage('Unit Tests') {
          steps {
            container('maven') {
              sh 'mvn test'
            }
          }
        }
      }
    }
    stage('Package') {
      parallel {
        stage('Create Jarfile') {
          steps {
            container('maven') {
              sh 'mvn package -DskipTests'
            }
          }
        }
      }
    }

    stage('Deploy to Dev') {
      steps {
        // TODO
        sh "echo done"
      }
    }
    
    stage('Build and Publish Image') {
        steps {
            container('kaniko') {
                sh '''#!/busybox/sh
                    /kaniko/executor \
                      --context="dir://${WORKSPACE}" \
                      --dockerfile="${WORKSPACE}/Dockerfile" \
                      --destination="docker.io/DEIN-USERNAME/dso-demo:${BUILD_NUMBER}"
                '''
            }
        }
    }

  }
}
