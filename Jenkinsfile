pipeline {
    agent any

    environment {
        IMAGE_NAME = '1suk/docker-lab'
        IMAGE_TAG = "pipeline-${env.BUILD_NUMBER}"
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 10, unit: 'MINUTES')
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                echo '===== GitHub Checkout ====='

                checkout scm

                sh '''
                    git log -1 --oneline
                    git rev-parse HEAD
                    ls -al
                '''
            }
        }

        stage('Environment Check') {
            steps {
                echo '===== Environment Check ====='

                sh '''
                    whoami
                    pwd
                    git --version
                    docker version
                    docker compose version
                '''
            }
        }

        stage('Test') {
            steps {
                echo '===== Project Validation ====='

                sh '''
                    set -e

                    echo "Checking Dockerfile"
                    test -s nginx/Dockerfile

                    echo "Checking HTML"
                    test -s nginx/index.html

                    echo "Checking Compose File"
                    test -s compose.yaml

                    echo "Checking Compose Configuration"
                    docker compose -f compose.yaml config -q

                    echo "All validation tests passed!"
                '''
            }
        }

        stage('Build') {
            steps {
                echo "Target Image: ${env.IMAGE_NAME}:${env.IMAGE_TAG}"
                echo 'Docker Build simulation'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy simulation'
            }
        }
    }

    post {
        always {
            echo 'Pipeline Finished!'
        }

        success {
            echo 'Pipeline Success!'
        }

        failure {
            echo 'Pipeline Failed!'
        }
    }
}