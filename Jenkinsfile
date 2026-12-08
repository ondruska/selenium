pipeline {
  agent any
  options {
    buildDiscarder(
      logRotator(
        artifactDaysToKeepStr: '3',
        artifactNumToKeepStr: '3',
        daysToKeepStr: '3',
        numToKeepStr: '3'
      )
    )
    disableConcurrentBuilds()
  }
  tools {
    jdk "Java 25"
    maven "Maven 3"
  }
  stages {
    stage("Build") {
      steps {
        withMaven {
          sh "./mvnw -Dmaven.test.skip clean package"
        }
      }
    }
    stage("Test") {
      steps {
        sh "podman run -d -p 4444:4444 --name selenium imac:8082/docker-group/selenium/standalone-firefox:latest"
        withMaven {
          sh "./mvnw test"
        }
      }
      post {
        always {
          junit "target/surefire-reports/*.xml"
          sh "podman container stop selenium"
          sh "podman container ls --all --filter name=selenium --quiet | xargs podman container rm"
        }
      }
    }
  }
  post {
    always {
      emailext  recipientProviders: [developers(), requestor()],
                subject: "Jenkins Build Notification: ${currentBuild.fullDisplayName}",
                body: """\
                  Build Status: ${currentBuild.currentResult}
                  Project: ${env.JOB_NAME}
                  Build Number: ${env.BUILD_NUMBER}
                  Build URL: ${env.BUILD_URL}
                  """
    }
  }
}
