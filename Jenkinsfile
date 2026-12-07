pipeline {
    agent any

    environment {
        IMAGE_NAME = '1suk/docker-lab'
        IMAGE_TAG = "pipeline-${env.BUILD_NUMBER}"
        DEPLOY_PROJECT = 'docker-lab'
        WEB_PORT = '8085'
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 10, unit: 'MINUTES')
        skipDefaultCheckout(true)
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm

                sh '''
                    git log -1 --oneline
                    git rev-parse HEAD
                '''
            }
        }

        stage('Environment Check') {
            steps {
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
                sh '''
                    set -e

                    test -s nginx/Dockerfile
                    test -s nginx/index.html
                    test -s compose.yaml

                    docker compose -f compose.yaml config -q

                    echo "All validation tests passed!"
                '''
            }
        }

        stage('Build') {
            steps {
                sh '''
                    set -e

                    docker build -t "$IMAGE_NAME:$IMAGE_TAG" ./nginx

                    docker image inspect "$IMAGE_NAME:$IMAGE_TAG" > /dev/null

                    echo "Image Build Success"
                '''
            }
        }

        stage('Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        set -e

                        DOCKER_CONFIG="$(mktemp -d)"
                        export DOCKER_CONFIG

                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$DOCKERHUB_TOKEN" | docker login \
                            -u "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        docker push "$IMAGE_NAME:$IMAGE_TAG"

                        docker logout

                        echo "Image Push Success"
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([
                    usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKERHUB_USERNAME',
                    passwordVariable: 'DOCKERHUB_TOKEN'
            )
        ]) {
                    sh '''
                set +x
                set -e

                DOCKER_CONFIG="$(mktemp -d)"
                export DOCKER_CONFIG

                trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                printf '%s' "$DOCKERHUB_TOKEN" | docker login \
                    -u "$DOCKERHUB_USERNAME" \
                    --password-stdin

                echo "===== Deployment Image ====="
                echo "$IMAGE_NAME:$IMAGE_TAG"

                echo "===== Compose Configuration ====="
                docker compose -p "$DEPLOY_PROJECT" config -q

                echo "===== Docker Compose Pull ====="
                docker compose -p "$DEPLOY_PROJECT" pull web

                echo "===== Docker Compose Up ====="
                docker compose -p "$DEPLOY_PROJECT" up -d --no-deps web

                echo "===== Deployment Status ====="
                docker compose -p "$DEPLOY_PROJECT" ps web

                docker logout

                echo "Deployment commands completed"
            '''
                }
            }
        }

        stage('Verify') {
            steps {
                sh '''
            set -e

            echo "===== HTTP Smoke Test ====="

            docker run --rm \
                --network "${DEPLOY_PROJECT}_default" \
                curlimages/curl \
                --fail \
                --silent \
                --show-error \
                --retry 5 \
                --retry-delay 2 \
                --retry-connrefused \
                --max-time 10 \
                http://web:80/ > response.html

            cat response.html

            grep -Fq "GitHub Push Auto Deployment" response.html

            echo "HTTP Smoke Test Passed!"
        '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline Finished!'
        }

        success {
            echo 'Pipeline Success!'
            echo "Image: ${env.IMAGE_NAME}:${env.IMAGE_TAG}"
        }

        failure {
            echo 'Pipeline Failed!'
        }
    }
}
