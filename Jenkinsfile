pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '20'))
    timeout(time: 60, unit: 'MINUTES')
  }

  parameters {
    choice(
      name: 'DEPLOY_TARGET',
      choices: ['none', 'local', 'remote'],
      description: 'Deployment target'
    )
    booleanParam(
      name: 'UPLOAD_ONLY',
      defaultValue: false,
      description: 'Build and upload Docker archive only (no tests, no deploy)'
    )
  }

  triggers {
    pollSCM('H/2 * * * *')
  }

  environment {
    PATH = "/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:${env.PATH}"
    MAVEN_REPO_LOCAL = "${WORKSPACE}/.m2"

    DEPLOY_ON_MAIN = "true"
    MAIN_BRANCH = "main"

    APP_ENVIRONMENT = "production"

    API_IMAGE_NAME = "app-api:latest"
    API_ARCHIVE_NAME = "app-api.tar.gz"

    // TODO: Configure via Jenkins environment variables or credentials
    REMOTE_HOST = "${REMOTE_HOST}"
    REMOTE_USER = "${REMOTE_USER}"
    REMOTE_APP_DIR = "${REMOTE_APP_DIR}"
    REMOTE_IMAGE_DIR = "${REMOTE_IMAGE_DIR}"
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
        sh 'git rev-parse --short HEAD || true'
      }
    }

    stage('Build and Tests') {
      when {
        expression { return !params.UPLOAD_ONLY }
      }
      options { timeout(time: 25, unit: 'MINUTES') }
      steps {
        sh '''
          set -e

          echo "PATH=$PATH"
          command -v mvn
          mvn -v

          MVN="mvn -B -ntp --no-transfer-progress -Dmaven.repo.local=${MAVEN_REPO_LOCAL}"

          ( while true; do echo "[jenkins] build running... $(date)"; sleep 30; done ) &
          KEEPALIVE_PID=$!

          set +e
          $MVN clean verify
          MVN_EXIT=$?
          set -e

          kill $KEEPALIVE_PID || true
          exit $MVN_EXIT
        '''
      }
      post {
        always {
          junit testResults: 'target/surefire-reports/*.xml,target/failsafe-reports/*.xml', allowEmptyResults: true
          archiveArtifacts artifacts: 'target/*.jar', allowEmptyArchive: true

          publishHTML([
            reportDir: 'target/site/jacoco',
            reportFiles: 'index.html',
            reportName: 'JaCoCo Coverage Report',
            allowMissing: true,
            alwaysLinkToLastBuild: true,
            keepAll: true
          ])
        }
      }
    }

    stage('Deploy Local (Docker Compose)') {
      when {
        expression {
          return !params.UPLOAD_ONLY &&
            params.DEPLOY_TARGET == "local" &&
            env.DEPLOY_ON_MAIN == "true" &&
            (env.BRANCH_NAME == env.MAIN_BRANCH || env.GIT_BRANCH == "origin/${env.MAIN_BRANCH}")
        }
      }
      options { timeout(time: 15, unit: 'MINUTES') }
      steps {
        withCredentials([
          string(credentialsId: 'app-space-id', variable: 'APP_SPACE_ID'),
          string(credentialsId: 'app-access-token', variable: 'APP_ACCESS_TOKEN')
        ]) {
          sh '''
            set -e

            if ! command -v docker >/dev/null 2>&1; then
              echo "[deploy-local] docker not available - skipping"
              exit 0
            fi

            if ! docker info >/dev/null 2>&1; then
              echo "[deploy-local] no Docker daemon access - skipping"
              exit 0
            fi

            [ -n "$APP_SPACE_ID" ] || (echo "Missing APP_SPACE_ID" && exit 1)
            [ -n "$APP_ACCESS_TOKEN" ] || (echo "Missing APP_ACCESS_TOKEN" && exit 1)

            export APP_ENVIRONMENT="${APP_ENVIRONMENT:-production}"

            docker compose down || true
            docker compose build
            docker compose up -d
            docker compose ps
          '''
        }
      }
    }

    stage('Build Docker Archive') {
      when {
        expression {
          return params.DEPLOY_TARGET == "remote" &&
            env.DEPLOY_ON_MAIN == "true" &&
            (env.BRANCH_NAME == env.MAIN_BRANCH || env.GIT_BRANCH == "origin/${env.MAIN_BRANCH}")
        }
      }
      steps {
        sh '''
          set -e

          docker build -t ${API_IMAGE_NAME} .
          docker save ${API_IMAGE_NAME} | gzip > ${API_ARCHIVE_NAME}

          ls -lh ${API_ARCHIVE_NAME}
        '''
        archiveArtifacts artifacts: "${API_ARCHIVE_NAME}"
      }
    }

    stage('Upload to Remote') {
      when {
        expression {
          return params.DEPLOY_TARGET == "remote" &&
            env.DEPLOY_ON_MAIN == "true" &&
            (env.BRANCH_NAME == env.MAIN_BRANCH || env.GIT_BRANCH == "origin/${env.MAIN_BRANCH}")
        }
      }
      steps {
        sshagent(credentials: ['remote-ssh-key']) {
          sh '''
            set -e

            ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${REMOTE_HOST} "mkdir -p ${REMOTE_IMAGE_DIR}"

            scp -o StrictHostKeyChecking=no ${API_ARCHIVE_NAME} \
              ${REMOTE_USER}@${REMOTE_HOST}:${REMOTE_IMAGE_DIR}/${API_ARCHIVE_NAME}
          '''
        }
      }
    }

    stage('Deploy Remote') {
      when {
        expression {
          return !params.UPLOAD_ONLY &&
            params.DEPLOY_TARGET == "remote"
        }
      }
      steps {
        sshagent(credentials: ['remote-ssh-key']) {
          sh '''
            set -e

            ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${REMOTE_HOST} "
              docker load < ${REMOTE_IMAGE_DIR}/${API_ARCHIVE_NAME}
              cd ${REMOTE_APP_DIR}
              docker compose --env-file .env.prod up -d
              docker compose ps
            "
          '''
        }
      }
    }
  }

  post {
    always {
      sh 'rm -f ${API_ARCHIVE_NAME} || true'
    }
    success {
      echo "SUCCESS"
    }
    failure {
      echo "FAILURE"
    }
  }
}
