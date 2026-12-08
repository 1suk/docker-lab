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

        stage('Ansible Check') {
            steps {
                sh 'ansible-playbook -i ansible/inventory.yml ansible/check.yml'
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

        stage('Save Previous Image') {
            steps {
                script {
                    env.PREVIOUS_IMAGE = sh(
                        script: '''
                            docker inspect \
                                --format '{{.Config.Image}}' \
                                "${DEPLOY_PROJECT}-web-1"
                        ''',
                        returnStdout: true
                    ).trim()

                    echo "Previous Image: ${env.PREVIOUS_IMAGE}"
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    env.DEPLOY_STARTED = 'true'
                }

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

                echo "===== Ansible Deployment ====="
                ansible-playbook \
                    -i ansible/inventory.yml \
                    ansible/deploy.yml \
                    -e "image_name=$IMAGE_NAME" \
                    -e "image_tag=$IMAGE_TAG" \
                    -e "deploy_project=$DEPLOY_PROJECT"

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

            script {
                if (env.DEPLOY_STARTED == 'true' &&
                    env.PREVIOUS_IMAGE?.trim()) {
                    echo '===== Rollback Start ====='
                    echo "Rollback Image: ${env.PREVIOUS_IMAGE}"

                    sh '''
                        set -e

                        export IMAGE_TAG="${PREVIOUS_IMAGE##*:}"

                        docker compose -p "$DEPLOY_PROJECT" \
                            up -d --no-deps --pull never web

                        docker compose -p "$DEPLOY_PROJECT" ps web

                        echo "===== Rollback HTTP Check ====="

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
                            http://web:80/

                        echo "Rollback Success!"
                    '''
                } else {
                    echo 'Rollback not required.'
                }
            }
        }
    }
}
