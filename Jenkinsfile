pipeline {
    agent any

    environment {
        IMAGE_NAME = '1suk/docker-lab'
        IMAGE_TAG = "pipeline-${env.BUILD_NUMBER}"
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 10, unit: 'MINUTES')
    }

    stages {
        stage('Environment Check') {
            steps {
                sh '''
                    whoami
                    pwd
                    docker --version
                '''
            }
        }

        stage('Image Information') {
            steps {
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Image Name: ${env.IMAGE_NAME}"
                echo "Image Tag: ${env.IMAGE_TAG}"

                sh '''
                    echo "Full Image: $IMAGE_NAME:$IMAGE_TAG"
                '''
            }
        }

        stage('Credentials Check') {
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

                        test -n "$DOCKERHUB_USERNAME"
                        test -n "$DOCKERHUB_TOKEN"

                        echo "Credentials binding success"
                    '''
                }
            }
        }

        stage('Build') {
            steps {
                echo 'Docker Build simulation'
                sh 'exit 1'
            }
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