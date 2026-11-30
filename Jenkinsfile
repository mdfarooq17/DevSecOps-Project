pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = 'devsecops-app'
        CONTAINER_NAME = 'devsecops-container'
        HOST_PORT = '8081'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Validation') {
            steps {
                script {
                    if (!fileExists('index.html')) {
                        error 'index.html file not found!'
                    }
                    echo 'index.html exists.'
                }
            }
        }

        stage('Security Scan') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    script {
                        def scannerHome = tool 'SonarScanner'
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate(abortPipeline: true)
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Deploy Application') {
            steps {
                sh "docker rm -f ${CONTAINER_NAME} || true"
                sh "docker run -d --name ${CONTAINER_NAME} -p 127.0.0.1:${HOST_PORT}:80 ${IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo "Website is ready at http://localhost:${HOST_PORT}"
        }
    }
}